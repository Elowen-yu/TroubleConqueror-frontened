<template>
  <view class="content">
    <image class="logo" src="@/static/logo.png"></image>
    <view class="text-area">
      <text class="title">Hello RuoYi</text>
    </view>
    
    <!-- 错题本入口 -->
    <view class="wrongbook-entry" @click="goToWrongbook">
      <view class="entry-card">
        <view class="entry-icon">
          <view class="iconfont icon-book"></view>
        </view>
        <view class="entry-content">
          <view class="entry-title">错题本系统</view>
          <view class="entry-desc">智能学习助手，助您攻克难题</view>
        </view>
        <view class="entry-arrow">
          <view class="iconfont icon-right"></view>
        </view>
      </view>
    </view>
    
  </view>
</template>

<script>
export default {
  methods: {
    goToWrongbook() {
      // 首页入口指向 tabBar 的首页，使用 switchTab 保证平台兼容
      this.$tab.switchTab('/pages/wrongbook/homepage')
    },
    
  }
}
</script>

<style scoped>
  .content {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }

  .logo {
    height: 200rpx;
    width: 200rpx;
    margin-top: 200rpx;
    margin-left: auto;
    margin-right: auto;
    margin-bottom: 50rpx;
  }

  .text-area {
    display: flex;
    justify-content: center;
    margin-bottom: 40px;
  }

  .title {
    font-size: 36rpx;
    color: #8f8f94;
  }

  /* 错题本入口样式 */
  .wrongbook-entry {
    width: 100%;
    max-width: 400px;
    margin-bottom: 15px;
  }

  .entry-card {
    background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
    border-radius: 16px;
    padding: 20px;
    display: flex;
    align-items: center;
    box-shadow: 0 4px 20px rgba(106, 17, 203, 0.3);
    transition: transform 0.2s;
  }

  .entry-card:active {
    transform: scale(0.98);
  }

  .entry-icon {
    width: 50px;
    height: 50px;
    background-color: rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 15px;
  }

  .entry-icon .iconfont {
    font-size: 24px;
    color: white;
  }

  .entry-content {
    flex: 1;
    color: white;
  }

  .entry-title {
    font-size: 18px;
    font-weight: 600;
    margin-bottom: 5px;
  }

  .entry-desc {
    font-size: 14px;
    opacity: 0.9;
  }

  .entry-arrow {
    color: white;
    opacity: 0.7;
  }

  .entry-arrow .iconfont {
    font-size: 16px;
  }

  
</style>
