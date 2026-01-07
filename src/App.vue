<template>
  <div id="app">
    <!-- 所有弹窗会在这里动态生成 -->
    <div 
      v-for="(popup, index) in activePopups" 
      :key="popup.id"
      :style="popup.style"
      :class="['popup', popup.animationClass]"
      @animationend="removePopup(popup.id)"
    >
      <div class="popup-content">
        <div class="popup-text">{{ popup.text }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// 弹窗内容列表
const messages = [
  "我想你可以永远陪在我身边",
  "我想你在学校要好好吃饭",
  "我想跟你吃好多好多顿漂亮饭",
  "我想跟你一起看好多好多部电影",
  "我想你的心里永远有我",
  "我想跟你一起看五点的日出",
  "我想跟你一起漫步在傍晚的海滩",
  "我想跟你拍好多张拍立得",
  "我想跟你手拉着手",
  "我想跟你画石膏娃娃",
  "我想跟你DIY对戒",
  "我想你一直拉着我的手",
  "我想每次见面都能和你热吻",
  "我想和你分享每一天",
  "我想每次吵架后我们都能好好沟通",
  "我想跟你一起逛超市",
  "我想跟你一起做蛋糕",
  "我想跟你一起做甜品",
  "我想跟你一起去游乐园",
  "我想跟你一起旅游",
  "我想每次你累了都能靠在我身上",
  "我想你可以跟我报备",
  "我想你可以跟我分享你的每一天",
  "我想跟你一起写情侣手账",
  "我想你难过了就告诉我",
  "我想跟你一起爬山",
  "我想跟你吃5:20的早餐",
  "我想你少点熬夜早点睡觉",
  "我想你每一天都在想我",
  "我想你生理期可以照顾好自己",
  "我想跟你一起看烟花",
  "我想跟你去动物园",
  "我想跟你一起看演唱会",
  "我想跟你养一只小狗",
  "我想跟你在公园散步",
  "我想跟你一起荡秋千",
  "我想搭你一起兜风",
  "我想你能一直拥抱着我",
  "我想跟你一起听歌",
  "我想跟你一起骑行",
  "我想打球的时候你可以陪着我",
  "我想跟你一起堆陶瓷",
  "我想跟你去逛小吃街",
  "我想跟你一起躺在绿茵上",
  "我想跟你穿情侣装",
  "我想跟你吃小蛋糕",
  "我想每晚跟你视频通话",
  "我想病痛远离你",
  "我想你能够健健康康",
  "我想你每一天都开开心心",
  "我想你身上的香味",
  "我想跟你一起做情侣钥匙扣",
  "我想跟你吃711便利店的小吃",
  "我想在我难过的时候你会安慰我",
  "我想你不开心了会跟我诉说",
  "我想你能够陪我看篮球赛",
  "我想跟你一起去野餐",
  "我想跟你过每一个七夕",
  "我想跟你一起烧烤",
  "我想跟你跨每一个新年",
  "我想用手机拍下我们的幸福",
  "我想你别把事情藏在心里",
  "我想送你的每一个礼物你都会喜欢",
  "我想跟你一起去香格里拉",
  "我想你不要为自己而烦恼焦虑",
  "我想跟你去照情侣相",
  "我想你困了就会趴在我的大腿上",
  "我想跟你一起看画展",
  "我想跟你一起去迪士尼乐园",
  "我想跟你一起放风筝",
  "我想跟你一起去市场买菜",
  "我想你陪我一起吃凌晨的宵夜",
  "我想跟你喝大碗的糖水",
  "我想跟你一起吃刨冰",
  "我想我们永远坚定的选择彼此",
  "我想我们一直信任对方",
  "我想你可以给我分享你拍下的照片",
  "我想捏着你的可爱的小脸蛋",
  "我想轻声细语地告诉你'我爱你'",
  "我想以后我们还能相爱",
  "我想跟你一起买菜做饭",
  "我想给你做一顿大餐",
  "我想跟你过每一个纪念日",
  "我想我们记得我们的承诺",
  "我想跟你有见家长的那天",
  "我想跟你一起泡温泉",
  "我想在雨天和你撑一把伞",
  "我想我们可以互相理解对方",
  "我想我们可以互相包容",
  "我想我们的距离可以短一点",
  "我想每一天都能见到你",
  "我想我们有共同的理想",
  "我想给你一场盛大的婚礼",
  "我想有一辆属于我们的小汽车",
  "我想跟你睡在同一张床上",
  "我想紧紧地抱着你",
  "我想跟你盖同一张被子",
  "我想跟你有一个双层的小房子",
  "我想跟你有一个温馨的家",
  "我想要给你幸福"
]

// 活跃弹窗数组
const activePopups = ref([])
let popupId = 0
let intervalId = null
let resizeTimeout = null

// 获取安全的弹窗位置
const getSafePosition = () => {
  const screenWidth = window.innerWidth
  const screenHeight = window.innerHeight
  const isMobile = screenWidth <= 768
  const popupWidth = isMobile ? 180 : 260
  
  // 计算安全区域
  const safeMargin = 15
  const maxLeft = screenWidth - popupWidth - safeMargin * 2
  
  // 在安全区域内随机生成位置
  let left = Math.random() * maxLeft + safeMargin
  let top = Math.random() * (screenHeight - 130) + safeMargin
  
  // 快速重叠检测（最多尝试5次）
  let isOverlapping = false
  let attempts = 0
  
  do {
    isOverlapping = false
    for (const popup of activePopups.value) {
      const popupLeft = parseFloat(popup.style.left)
      const popupTop = parseFloat(popup.style.top)
      
      if (
        Math.abs(left - popupLeft) < popupWidth + 20 &&
        Math.abs(top - popupTop) < 80 + 20
      ) {
        isOverlapping = true
        left = Math.random() * maxLeft + safeMargin
        top = Math.random() * (screenHeight - 130) + safeMargin
        attempts++
        break
      }
    }
  } while (isOverlapping && attempts < 5)
  
  return { 
    left: `${Math.max(safeMargin, Math.min(left, maxLeft + safeMargin))}px`, 
    top: `${Math.max(safeMargin, Math.min(top, screenHeight - 130))}px`,
    width: `${popupWidth}px`
  }
}

// 添加新弹窗
const addPopup = () => {
  // 如果已经有太多弹窗，清理最旧的一个
  if (activePopups.value.length >= 12) {
    activePopups.value.shift()
  }
  
  // 随机选择消息（使用循环索引确保每条消息都能显示）
  const usedIndices = activePopups.value.map(p => p.index)
  let randomIndex = Math.floor(Math.random() * messages.length)
  
  // 如果这条消息最近显示过，尝试找不同的
  if (usedIndices.length > 0) {
    for (let i = 0; i < 3; i++) {
      if (usedIndices.includes(randomIndex)) {
        randomIndex = Math.floor(Math.random() * messages.length)
      } else {
        break
      }
    }
  }
  
  const message = messages[randomIndex]
  popupId++
  
  // 创建弹窗对象
  const newPopup = {
    id: popupId,
    text: message,
    index: randomIndex,
    number: randomIndex + 1,
    style: getSafePosition(),
    animationClass: 'popup-fade-in'
  }
  
  // 添加到活跃弹窗列表
  activePopups.value.push(newPopup)
  
  // 2.5秒后标记为淡出
  setTimeout(() => {
    const popupIndex = activePopups.value.findIndex(p => p.id === newPopup.id)
    if (popupIndex !== -1) {
      activePopups.value[popupIndex].animationClass = 'popup-fade-out'
    }
  }, 2500)
}

// 移除弹窗
const removePopup = (id) => {
  const popupIndex = activePopups.value.findIndex(p => p.id === id)
  if (popupIndex !== -1 && activePopups.value[popupIndex].animationClass === 'popup-fade-out') {
    activePopups.value.splice(popupIndex, 1)
  }
}

// 更新所有弹窗位置
const updatePopupPositions = () => {
  activePopups.value.forEach(popup => {
    popup.style = getSafePosition()
  })
}

// 处理窗口大小变化
const handleResize = () => {
  if (resizeTimeout) clearTimeout(resizeTimeout)
  resizeTimeout = setTimeout(() => {
    updatePopupPositions()
  }, 200)
}

// 初始化弹窗系统 - 流畅不间断版本
const initPopups = () => {
  // 清除可能存在的定时器
  if (intervalId) clearInterval(intervalId)
  
  // 先清空所有弹窗
  activePopups.value = []
  
  // 立即添加初始弹窗
  for (let i = 0; i < 4; i++) {
    setTimeout(() => addPopup(), i * 200)
  }
  
  // 设置流畅的弹窗生成节奏
  intervalId = setInterval(() => {
    if (activePopups.value.length < 10) {
      // 如果弹窗较少，加快生成速度
      addPopup()
    } else {
      // 保持稳定的生成速度
      setTimeout(() => addPopup(), Math.random() * 400 + 200)
    }
  }, 300)
  
  // 额外的快速生成器（用于创建不间断效果）
  setInterval(() => {
    if (activePopups.value.length < 6) {
      addPopup()
    }
  }, 800)
}

// 页面加载时启动
onMounted(() => {
  // 设置视口高度
  document.documentElement.style.setProperty('--vh', `${window.innerHeight * 0.01}px`)
  
  // 监听窗口大小变化
  window.addEventListener('resize', handleResize)
  window.addEventListener('orientationchange', handleResize)
  
  // 初始化弹窗
  setTimeout(() => {
    initPopups()
  }, 300)
})

// 组件卸载时清理
onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId)
  if (resizeTimeout) clearTimeout(resizeTimeout)
  window.removeEventListener('resize', handleResize)
  window.removeEventListener('orientationchange', handleResize)
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  -webkit-text-size-adjust: 100%;
  -moz-text-size-adjust: 100%;
  -ms-text-size-adjust: 100%;
  text-size-adjust: 100%;
}

#app {
  width: 100vw;
  height: 100vh;
  height: calc(var(--vh, 1vh) * 100);
  overflow: hidden;
  position: fixed;
  top: 0;
  left: 0;
  background: #000;
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;
}

.popup {
  position: absolute;
  min-width: 180px;
  max-width: 260px;
  width: auto;
  background: #edf2fa;
  border-radius: 20px;
  padding: 20px 24px;
  
  z-index: 100;
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.95);
  transform-origin: center;
  word-wrap: break-word;
  word-break: break-word;
  overflow-wrap: break-word;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  transition: all 0.2s ease;
}



.popup-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  position: relative;
}

.popup-text {
  font-size: 16px;
  color: #000;
  line-height: 1.6;
  font-weight: 500;
  width: 100%;
  text-align: left;
  font-family: 'Microsoft YaHei', 'PingFang SC', 'Hiragino Sans GB', sans-serif;
  letter-spacing: 0.3px;
}

/* 弹窗进入动画 - 更流畅 */
.popup-fade-in {
  animation: fadeInScale 0.35s cubic-bezier(0.2, 0.9, 0.3, 1.2) forwards;
}

@keyframes fadeInScale {
  0% {
    opacity: 0;
    transform: translateY(20px) scale(0.92);
  }
  60% {
    opacity: 1;
    transform: translateY(-3px) scale(1.02);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

/* 弹窗退出动画 - 更平滑 */
.popup-fade-out {
  animation: fadeOutScale 0.4s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

@keyframes fadeOutScale {
  0% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  100% {
    opacity: 0;
    transform: translateY(-10px) scale(0.96);
  }
}

/* 手机响应式调整 */
@media (max-width: 768px) {
  .popup {
    min-width: 160px;
    max-width: 220px;
    padding: 18px 20px;
    border-radius: 18px;
  }
  
  .popup-text {
    font-size: 15px;
    line-height: 1.5;
  }
  
  /* 确保弹窗在手机上不会超出屏幕 */
  .popup {
    max-width: calc(100vw - 40px) !important;
  }
}

/* 小屏手机调整 */
@media (max-width: 480px) {
  .popup {
    min-width: 140px;
    max-width: 200px;
    padding: 16px 18px;
    border-radius: 16px;
  }
  
  .popup-text {
    font-size: 14px;
    line-height: 1.5;
  }
}

/* 横屏模式调整 */
@media (max-height: 500px) and (orientation: landscape) {
  .popup {
    max-width: 200px;
    padding: 14px 16px;
  }
  
  .popup-text {
    font-size: 14px;
  }
}

/* 防止手机上的点击延迟 */
@media (hover: none) and (pointer: coarse) {
  .popup:hover {
    transform: none;
  }
}

/* 支持深色模式 */
@media (prefers-color-scheme: dark) {
  #app {
    background: linear-gradient(135deg, #2a0f1a 0%, #1a0a12 100%);
  }
  
  .popup {
    background: linear-gradient(145deg, rgba(50, 20, 35, 0.95), rgba(40, 15, 25, 0.92));
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: 
      0 8px 30px rgba(255, 60, 100, 0.15),
      0 4px 12px rgba(255, 60, 100, 0.08),
      0 0 0 1px rgba(255, 255, 255, 0.05) inset;
  }
  
  .popup-text {
    color: #ff8fab;
  }
  
  .popup:hover {
    box-shadow: 
      0 12px 40px rgba(255, 60, 100, 0.2),
      0 6px 20px rgba(255, 60, 100, 0.12),
      0 0 0 1px rgba(255, 255, 255, 0.08) inset;
  }
}

/* 性能优化 */
.popup {
  will-change: transform, opacity;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

/* 减少动画抖动 */
@media (prefers-reduced-motion: reduce) {
  .popup-fade-in,
  .popup-fade-out {
    animation-duration: 0.2s;
  }
}
</style>