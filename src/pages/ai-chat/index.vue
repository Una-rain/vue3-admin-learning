<script lang="ts" setup>
import { ElMessage } from "element-plus" // 用来提示加载、错误信息
import { onUpdated, ref } from "vue"

defineOptions({
  // 命名当前组件
  name: "AIChat"
})

// 消息列表：一开始就给一句AI欢迎语
const messages = ref([
  { role: "ai", content: "你好！我是ai学习助手" }
])

// 新增输入框内容
const inputText = ref("")

const messageListRef = ref<HTMLElement | null>(null) // 新增

// 发送消息
function sendMessage() {
  // 1.如果空内容，不发送
  if (!inputText.value.trim()) return

  // 2.先把用户输入存起来！
  const userText = inputText.value.trim()

  // 3.把用户消息加入列表
  messages.value.push({
    role: "user",
    content: inputText.value
  })

  // 4.清空输入框
  inputText.value = ""

  // 5.“正在思考”效果
  messages.value.push({
    role: "ai",
    content: "正在思考..."
  })

  // 6.真正AI接口
  fetch(`https://api.vvhan.com/api/chat?msg=${encodeURIComponent(userText)}`)
    .then((res) => {
      if (!res.ok) throw new Error("请求失败")
      return res.json()
    })
    .then((data) => {
      messages.value.pop()
      messages.value.push({
        role: "ai",
        content: data.data || "暂时无法回答"
      })
    })
    .catch(() => {
      messages.value.pop()
      ElMessage.error("AI请求失败，请稍后再试")
    })
}

// 自动滚到底部
function scrollToBottom() {
  const el = messageListRef.value
  if (el) {
    el.scrollTop = el.scrollHeight
  }
}

// 监听页面滚动，自动滚动
onUpdated(() => {
  scrollToBottom()
})
</script>

<template>
  <div class="ai-chat">
    <!-- 消息列表：一开始就给一句AI欢迎语 -->
    <div class="message-list" ref="messageListRef">
      <div
        v-for="(msg, index) in messages"
        :key="index"
        class="msg" :class="msg.role"
      >
        {{ msg.content }}
      </div>
    </div>

    <!-- 输入框区域 -->
    <div class="input-area">
      <el-input
        v-model="inputText"
        placeholder="说点什么..."
        @keyup.enter="sendMessage"
        type="textarea"
        :rows="1"
      />
      <el-button type="primary" @click="sendMessage">
        发送
      </el-button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.ai-chat {
  height: calc(100vh - 105px);
  display: flex;
  flex-direction: column;
  padding: 20px;
  background: #f5f7fa;
}
.message-list {
  flex: 1;
  overflow-y: auto;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 12px;

  //滚条美化
  &::-webkit-scrollbar {
    width: 6px;
  }
  &::-webkit-scrollbar-thumb {
    background: #ddd;
    border-radius: 3px;
  }
}

.msg {
  max-width: 70%;
  padding: 10px 14px;
  border-radius: 12px;
  font-size: 14px;
  line-height: 1.5;

  &.ai {
    background: white;
    align-self: flex-start;
  }

  &.user {
    background: #0052d9;
    color: white;
    align-self: flex-end;
  }
}

.input-area {
  display: flex;
  gap: 10px;
  margin-top: 10px;
  align-items: flex-end;
}
</style>
