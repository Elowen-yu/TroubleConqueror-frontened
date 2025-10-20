<template>
  <view class="stat-container">
    <uni-section title="统计概览" type="line"></uni-section>

    <view class="stats-cards">
      <view class="card">
        <view class="label">总错题数</view>
        <view class="num">127</view>
      </view>
      <view class="card">
        <view class="label">本周新增</view>
        <view class="num">12</view>
      </view>
      <view class="card">
        <view class="label">已掌握</view>
        <view class="num">43</view>
      </view>
    </view>

    <uni-section title="趋势图（占位）" type="line"></uni-section>
    <view class="chart-placeholder">图表组件接入中...</view>
  </view>
</template>

<script>
export default { name: 'WrongbookStatistic' }
</script>

<style lang="scss" scoped>
.stat-container { padding: 12px; }
.stats-cards { display: flex; gap: 10px; margin: 10px 0 16px; }
.card { flex: 1; background: #fff; border-radius: 12px; padding: 12px; text-align: center; box-shadow: 0 1px 4px rgba(0,0,0,.06); }
.label { font-size: 12px; color: #6c757d; }
.num { font-size: 20px; font-weight: 600; color: #6a11cb; margin-top: 4px; }
.chart-placeholder { height: 180px; border-radius: 12px; background: repeating-linear-gradient(45deg, #f3f4f6, #f3f4f6 10px, #eef0f3 10px, #eef0f3 20px); display: flex; align-items: center; justify-content: center; color: #888; }
</style>
