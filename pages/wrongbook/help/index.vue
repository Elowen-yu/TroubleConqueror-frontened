<template>
  <view class="help-container">
    <view class="list-title">
      <view class="text-title">
        <view class="iconfont icon-help"></view>其他问题
      </view>
      <view class="childList">
        <view class="question" hover-class="hover" @click="handleText(item)" v-for="(item, idx) in list" :key="idx">
          <view class="text-item">{{ item.title }}</view>
          <view class="line" v-if="idx !== list.length - 1"></view>
        </view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      list: [
        { title: '如何退出登录？', content: '请点击[我的] - [应用设置] - [退出登录]即可退出登录' },
        { title: '如何修改用户头像？', content: '请点击[我的] - [选择头像] - [点击提交]即可更换用户头像' },
        { title: '如何修改登录密码？', content: '请点击[我的] - [应用设置] - [修改密码]即可修改登录密码' }
      ]
    }
  },
  methods: {
    handleText(item) {
      this.$tab.navigateTo(`/pages/common/textview/index?title=${item.title}&content=${item.content}`)
    }
  }
}
</script>

<style lang="scss" scoped>
page { background-color: #f8f8f8; }
.help-container { margin-bottom: 100rpx; padding: 30rpx; }
.list-title { margin-bottom: 30rpx; }
.childList { background: #ffffff; box-shadow: 0px 0px 10rpx rgba(193,193,193,.2); border-radius: 16rpx; margin-top: 10rpx; }
.line { width: 100%; height: 1rpx; background-color: #F5F5F5; }
.text-title { color: #303133; font-size: 32rpx; font-weight: bold; margin-left: 10rpx; .iconfont{ font-size:16px; margin-right:10rpx; } }
.text-item { font-size: 28rpx; padding: 24rpx; }
.question { color: #606266; font-size: 28rpx; }
</style>
