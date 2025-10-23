<template>
  <view class="manage-container">
    <uni-section title="错题本" type="line"></uni-section>

    <view class="toolbar">
      <button v-if="$auth.hasPermi('trouble:question:add')" class="btn" type="primary" @click="handleAdd">新增错题</button>
      <button class="btn" @click="handleFilter">筛选</button>
    </view>

    <view class="list">
      <view class="list-item" v-for="(item, index) in items" :key="index" @click="handleView(item)">
        <view class="subject">{{ item.subject }}</view>
        <view class="question">{{ item.question }}</view>
        <view class="meta">{{ item.date }}</view>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  name: 'WrongbookManage',
  data() {
    return {
      items: [
        { subject: '数学', question: '求sin(π/3)的值', date: '今天' },
        { subject: '物理', question: '牛顿第二定律应用', date: '昨天' }
      ]
    }
  },
  methods: {
    handleAdd() { uni.navigateTo({ url: '/pages/wrongbook/add' }) },
    handleFilter() { this.$modal.showToast('筛选功能开发中...') },
    handleView(item) { console.log(item); this.$modal.showToast('查看详情开发中...') }
  }
}
</script>

<style lang="scss" scoped>
.manage-container { padding: 12px; }
.toolbar { display: flex; gap: 10px; margin-bottom: 12px; }
.btn { height: 36px; line-height: 36px; }
.list-item { background: #fff; border-radius: 10px; padding: 12px; margin-bottom: 10px; box-shadow: 0 1px 4px rgba(0,0,0,.06); }
.subject { font-weight: 600; margin-bottom: 4px; }
.question { font-size: 12px; color: #666; margin-bottom: 6px; }
.meta { font-size: 12px; color: #9aa0a6; }
</style>
