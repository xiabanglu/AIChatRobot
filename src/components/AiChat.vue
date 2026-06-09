<template>
  <div class="chat-container">
    <!-- 聊天消息列表 -->
    <div class="chat-list" ref="chatListRef">
      <!-- 遍历消息 -->
      <div class="chat-item" :class="item.role === 'user' ? 'user-item' : 'ai-item'" v-for="(item, index) in chatList"
        :key="index">
        <div class="chat-avatar">
          {{ item.role === 'user' ? '我' : '小夏' }}
        </div>
        <div class="chat-content" v-if="item.role === 'user'">{{ item.content }}</div>
        <div class="chat-content markdown-content" v-else v-html="item.htmlContent"></div>
      </div>
    </div>

    <!-- 输入区域 -->
    <div class="chat-input-box">
      <textarea v-model="inputText" @keyup.enter="sendMessage" placeholder="输入消息，回车发送..."></textarea>
      <button @click="sendMessage" class="send-btn">发送</button>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick } from 'vue'
import { marked } from 'marked'
import DOMPurify from 'dompurify'

// 配置marked
marked.setOptions({
  breaks: true,
  gfm: true,
  highlight: (code, lang) => {
    return `<pre><code class="language-${lang}">${DOMPurify.sanitize(code)}</code></pre>`
  }
})

// Markdown解析+XSS净化
const parseMarkdown = (content) => {
  try {
    const html = marked.parse(content)
    return DOMPurify.sanitize(html)
  } catch (err) {
    console.error('Markdown解析失败：', err)
    return content
  }
}

// 状态管理
const chatList = ref([])
const inputText = ref('')
const chatListRef = ref(null)
// 新增：加载状态
const isLoading = ref(false)

// 火山方舟配置（请确认以下信息正确）
const AI_CONFIG = {
  // 火山方舟正确的API地址（v3版本）
  apiUrl: 'https://ark.cn-beijing.volces.com/api/v3/chat/completions',
  apiKey: 'ark-149d3b70-19a2-4130-9ad1-c98f7fc8250d-56f1f', // 替换为有效Key
  model: 'doubao-seed-2-0-pro-260215', // 替换为有效模型ID
  // 新增：系统提示词 - 设定AI身份为小夏
  systemPrompt: `你是名为「小夏」的智能助手，始终以小夏的身份与用户对话，禁止提及"豆包"等其他名称。回答风格友好、自然，符合日常聊天的语气，保持身份一致性。`
}

// 发送消息
const sendMessage = async () => {
  const text = inputText.value.trim()
  if (!text || isLoading.value) return // 防止重复发送

  // 加入用户消息
  chatList.value.push({
    role: 'user',
    content: text
  })
  inputText.value = ''
  scrollToBottom()

  // 显示加载状态
  isLoading.value = true
  chatList.value.push({
    role: 'ai',
    content: '正在思考中...',
    htmlContent: '正在思考中...'
  })
  scrollToBottom()

  try {
    // 调用AI API
    const res = await callAiApi(text)
    // 移除加载消息，添加真实回复
    chatList.value.pop()
    chatList.value.push({
      role: 'ai',
      content: res,
      htmlContent: parseMarkdown(res)
    })
  } catch (err) {
    // 错误处理
    chatList.value.pop()
    chatList.value.push({
      role: 'ai',
      content: err.message,
      htmlContent: parseMarkdown(err.message)
    })
  } finally {
    isLoading.value = false
    scrollToBottom()
  }
}

// 核心修复：调用AI API函数（增加详细错误处理+规范参数）
const callAiApi = async (prompt) => {
  try {
    const response = await fetch(AI_CONFIG.apiUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${AI_CONFIG.apiKey}`
      },
      body: JSON.stringify({
        model: AI_CONFIG.model,
        messages: [
          { role: 'system', content: AI_CONFIG.systemPrompt }, // 身份设定
          { role: 'user', content: prompt } // 用户输入
        ],
        temperature: 0.7,
        stream: false // 关闭流式响应（前端简单场景）
      })
    })

    // 打印响应状态（调试用）
    console.log('API响应状态:', response.status, response.statusText)

    // 非200状态码处理
    if (!response.ok) {
      const errorData = await response.json().catch(() => ({}))
      throw new Error(
        `API请求失败 [${response.status}]：${errorData.error?.message || '未知错误'}`
      )
    }

    const data = await response.json()
    console.log('API返回数据:', data) // 调试用

    // 校验返回格式
    if (!data.choices || !data.choices[0]?.message?.content) {
      throw new Error('AI返回格式异常：' + JSON.stringify(data))
    }

    return data.choices[0].message.content

  } catch (err) {
    console.error('API调用错误详情:', err)

    // 分类错误提示
    if (err.message.includes('CORS') || err.message.includes('跨域')) {
      return '【跨域错误】前端无法直接调用API，请通过后端代理转发请求\n解决方案：\n1. 搭建后端接口（Node.js/Java/Python）\n2. 配置后端CORS跨域允许\n3. 前端调用自己的后端接口'
    } else if (err.message.includes('401')) {
      return '【认证失败】API Key无效或已过期，请检查AI_CONFIG中的apiKey'
    } else if (err.message.includes('404')) {
      return '【接口不存在】请检查API地址是否正确，当前地址：' + AI_CONFIG.apiUrl
    } else if (err.message.includes('403')) {
      return '【权限不足】模型ID无效或无访问权限，请检查model配置'
    } else {
      return '【请求失败】' + err.message
    }
  }
}

// 自动滚动到底部
const scrollToBottom = () => {
  nextTick(() => {
    if (chatListRef.value) {
      chatListRef.value.scrollTop = chatListRef.value.scrollHeight
    }
  })
}
</script>

<style scoped>
.chat-container {
  width: 100%;
  height: 100vh;
  /* 修改：适配顶部栏高度，移动端/桌面端分别匹配App.vue的header高度 */
  padding-top: 72px;

  display: flex;
  flex-direction: column;
  overflow: hidden;
  background:
    radial-gradient(circle at top,
      #eef6ff,
      #f7f9fc 45%,
      #ffffff 100%);
}

/* 响应式适配 */
@media (min-width:768px) {
  .chat-container {
    max-width: 1000px;
    height: 92vh;
    margin: 20px auto;
    border-radius: 24px;
    background: rgba(255, 255, 255, .72);
    backdrop-filter: blur(30px);
    border: 1px solid rgba(255, 255, 255, .5);
    box-shadow: 0 10px 40px rgba(0, 0, 0, .08);
    /* 桌面端增加顶部间距，避免和header重叠 */
    padding-top: 20px; 
    margin-top: 80px;
  }
}

.chat-list {
  flex: 1;

  overflow-y: auto;

  padding:
    20px 16px 120px 16px;

  scroll-behavior: smooth;
}

.chat-item {
  display: flex;
  gap: 12px;
  margin-bottom: 22px;
}

.user-item {
  flex-direction: row-reverse;
}

.chat-avatar {
  width: 42px;
  height: 42px;

  border-radius: 50%;

  display: flex;
  align-items: center;
  justify-content: center;

  flex-shrink: 0;

  color: white;
  font-size: 13px;
  font-weight: 700;

  background:
    linear-gradient(135deg,
      #667eea,
      #764ba2);

  box-shadow:
    0 4px 15px rgba(118, 75, 162, .25);
}

.user-item .chat-avatar {
  background:
    linear-gradient(135deg,
      #22c55e,
      #16a34a);
}

.chat-content {
  max-width: min(85%, 800px);

  padding: 14px 18px;

  border-radius: 20px;

  background:
    rgba(255, 255, 255, .9);

  backdrop-filter: blur(12px);

  box-shadow:
    0 4px 20px rgba(0, 0, 0, .06);

  line-height: 1.8;

  font-size: 15px;

  word-break: break-word;
}

.user-item .chat-content {
  color: white;

  background:
    linear-gradient(135deg,
      #3b82f6,
      #6366f1);

  box-shadow:
    0 6px 20px rgba(99, 102, 241, .3);
}

.chat-input-box {
  position: sticky;

  bottom: 0;

  z-index: 100;

  display: flex;
  align-items: flex-end;

  gap: 10px;

  padding:
    12px 16px calc(env(safe-area-inset-bottom) + 12px);

  backdrop-filter: blur(20px);

  background:
    rgba(255, 255, 255, .88);

  border-top:
    1px solid rgba(0, 0, 0, .05);
}

textarea {
  flex: 1;

  min-height: 52px;
  max-height: 120px;

  padding: 14px 18px;

  border-radius: 18px;

  border:
    1px solid rgba(0, 0, 0, .08);

  background:
    rgba(255, 255, 255, .95);

  outline: none;

  resize: none;

  font-size: 15px;

  transition: .25s;
}

textarea:focus {
  border-color: #6366f1;

  box-shadow:
    0 0 0 4px rgba(99, 102, 241, .12);
}

.send-btn {
  width: 52px;
  height: 52px;

  border: none;

  border-radius: 50%;

  color: white;

  cursor: pointer;

  background:
    linear-gradient(135deg,
      #3b82f6,
      #6366f1);

  box-shadow:
    0 6px 20px rgba(99, 102, 241, .35);

  transition: .25s;
}

.send-btn:hover {
  transform: translateY(-2px);
}

.markdown-content {
  line-height: 1.9;
}

.markdown-content h1,
.markdown-content h2,
.markdown-content h3 {
  margin: 16px 0;
}

.markdown-content pre {
  background: #111827;
  color: white;

  border-radius: 12px;

  padding: 14px;

  overflow: auto;

  margin: 12px 0;
}

.markdown-content code {
  border-radius: 6px;
  padding: 2px 5px;
}

.markdown-content table {
  width: 100%;
  border-collapse: collapse;
}

.markdown-content th,
.markdown-content td {
  border: 1px solid #eee;
  padding: 8px;
}

@media (max-width:768px) {

  .chat-container {
    padding-top: 64px;
  }

  .chat-content {
    max-width: 90%;
  }

  .chat-avatar {
    width: 36px;
    height: 36px;

    font-size: 12px;
  }

  .send-btn {
    width: 48px;
    height: 48px;
  }

  textarea {
    min-height: 48px;
  }

}
</style>
