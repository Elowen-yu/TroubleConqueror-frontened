<template>
  <view class="wrongbook-homepage">
    <!-- 顶部导航 -->
    <view class="header">
      <view class="header-content">
        <view class="app-title">错题本</view>
        <view class="user-info">
          <view class="user-avatar">{{ userInitial }}</view>
        </view>
      </view>
    </view>
    
    <view class="container">
      <!-- 搜索栏 -->
      <view class="search-bar">
        <view class="iconfont icon-search search-icon"></view>
        <input type="text" placeholder="搜索错题、科目或知识点..." v-model="searchKeyword" @input="handleSearch" />
      </view>
      
      <!-- 统计卡片 -->
      <view class="stats-cards">
        <view class="stat-card">
          <view class="stat-label">总错题数</view>
          <view class="stat-number">{{ statistics.total }}</view>
        </view>
        <view class="stat-card">
          <view class="stat-label">本周新增</view>
          <view class="stat-number">{{ statistics.weekly }}</view>
        </view>
        <view class="stat-card">
          <view class="stat-label">已掌握</view>
          <view class="stat-number">{{ statistics.mastered }}</view>
        </view>
      </view>
      
      <!-- 功能模块 -->
      <uni-section title="核心功能" type="line" class="section-title">
        <template v-slot:right>
          <text class="view-all" @click="handleViewAll">全部功能</text>
        </template>
      </uni-section>
      
      <view class="modules-grid">
        <view v-if="$auth.hasPermi('trouble:question:add')" class="module-card" @click="handleAddQuestion">
          <view class="module-icon add-icon">
            <view class="iconfont icon-plus"></view>
          </view>
          <view class="module-title">添加错题</view>
          <view class="module-desc">手动录入或OCR识别</view>
        </view>
        
        <view class="module-card" @click="handleCameraOCR">
          <view class="module-icon camera-icon">
            <view class="iconfont icon-camera"></view>
          </view>
          <view class="module-title">拍照识别</view>
          <view class="module-desc">智能OCR文字提取</view>
        </view>
        
        <view class="module-card" @click="handleManageQuestions">
          <view class="module-icon manage-icon">
            <view class="iconfont icon-list"></view>
          </view>
          <view class="module-title">错题管理</view>
          <view class="module-desc">增删改查与分类</view>
        </view>
        
        <view class="module-card" @click="handleCategoryManage">
          <view class="module-icon category-icon">
            <view class="iconfont icon-folder"></view>
          </view>
          <view class="module-title">分组管理</view>
          <view class="module-desc">按科目知识点分类</view>
        </view>
      </view>
      
      <!-- 最近错题 -->
      <uni-section title="最近错题" type="line" class="section-title">
        <template v-slot:right>
          <text class="view-all" @click="handleViewAllQuestions">查看全部</text>
        </template>
      </uni-section>
      
      <view class="recent-errors">
        <view class="error-item" v-for="(item, index) in recentQuestions" :key="index" @click="handleViewQuestion(item)">
          <view class="error-content">
            <view class="error-subject">{{ item.subject }}</view>
            <view class="error-question">{{ item.question }}</view>
          </view>
          <view class="error-date">{{ item.date }}</view>
        </view>
      </view>
    </view>
    
    <!-- 浮动按钮 -->
    <view class="floating-btn" @click="handleCameraOCR">
      <view class="iconfont icon-camera"></view>
    </view>
  </view>
</template>

<script>
export default {
  name: 'WrongbookHomepage',
  data() {
    return {
      searchKeyword: '',
      statistics: {
        total: 127,
        weekly: 12,
        mastered: 43
      },
      recentQuestions: [
        {
          subject: '数学 - 三角函数',
          question: '求sin(π/3)的值',
          date: '今天'
        },
        {
          subject: '物理 - 力学',
          question: '牛顿第二定律公式应用',
          date: '昨天'
        },
        {
          subject: '英语 - 语法',
          question: '虚拟语气条件句',
          date: '2天前'
        }
      ]
    }
  },
  computed: {
    userInitial() {
      const name = this.$store.state.user.name || '学'
      return name.charAt(0).toUpperCase()
    }
  },
  methods: {
    handleSearch() {
      console.log('搜索关键词:', this.searchKeyword)
      // TODO: 实现搜索功能
    },
    handleAddQuestion() {
      uni.navigateTo({ url: '/pages/wrongbook/add' })
    },
    handleCameraOCR() {
      this.$modal.showToast('拍照识别功能开发中...')
    },
    handleManageQuestions() {
      this.$modal.showToast('错题管理功能开发中...')
    },
    handleCategoryManage() {
      this.$modal.showToast('分组管理功能开发中...')
    },
    handleViewAll() {
      this.$modal.showToast('查看全部功能开发中...')
    },
    handleViewAllQuestions() {
      this.$modal.showToast('查看全部错题功能开发中...')
    },
    handleViewQuestion(item) {
      console.log('查看错题:', item)
      this.$modal.showToast('查看错题详情功能开发中...')
    }
  }
}
</script>

<style lang="scss" scoped>
.wrongbook-homepage {
  min-height: 100vh;
  background-color: #f5f7fa;
  padding-bottom: 70px;
}

.container {
  padding: 0 15px;
}

/* 顶部导航 */
.header {
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  color: white;
  padding: 15px;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.app-title {
  font-size: 20px;
  font-weight: 600;
}

.user-info {
  display: flex;
  align-items: center;
}

.user-avatar {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background-color: rgba(255, 255, 255, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 16px;
}

/* 搜索栏 */
.search-bar {
  background-color: white;
  border-radius: 20px;
  padding: 10px 15px;
  margin: 15px 0;
  display: flex;
  align-items: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.search-icon {
  color: #6c757d;
  margin-right: 10px;
  font-size: 16px;
}

.search-bar input {
  border: none;
  outline: none;
  width: 100%;
  font-size: 14px;
  background: transparent;
}

/* 统计卡片 */
.stats-cards {
  display: flex;
  justify-content: space-between;
  margin: 15px 0;
}

.stat-card {
  background-color: white;
  border-radius: 12px;
  padding: 15px;
  flex: 1;
  margin: 0 5px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.stat-number {
  font-size: 24px;
  font-weight: 600;
  margin: 5px 0;
  color: #6a11cb;
}

.stat-label {
  font-size: 12px;
  color: #6c757d;
}

/* 功能模块 */
.section-title {
  margin: 20px 0 15px;
}

.view-all {
  font-size: 14px;
  color: #6a11cb;
  font-weight: normal;
}

.modules-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin-bottom: 20px;
}

.module-card {
  background-color: white;
  border-radius: 12px;
  padding: 20px 15px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s, box-shadow 0.2s;
  text-align: center;
}

.module-card:active {
  transform: scale(0.98);
}

.module-icon {
  width: 50px;
  height: 50px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 10px;
  font-size: 24px;
}

.add-icon {
  background-color: #e7f1ff;
  color: #007bff;
}

.camera-icon {
  background-color: #e7f7ef;
  color: #28a745;
}

.manage-icon {
  background-color: #fff3cd;
  color: #856404;
}

.category-icon {
  background-color: #f0e7ff;
  color: #6f42c1;
}

.module-title {
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 5px;
}

.module-desc {
  font-size: 12px;
  color: #6c757d;
}

/* 最近错题 */
.recent-errors {
  background-color: white;
  border-radius: 12px;
  padding: 15px;
  margin: 15px 0;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.error-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
}

.error-item:last-child {
  border-bottom: none;
}

.error-subject {
  font-weight: 600;
  font-size: 14px;
}

.error-question {
  font-size: 12px;
  color: #6c757d;
  margin-top: 3px;
}

.error-date {
  font-size: 12px;
  color: #adb5bd;
}

/* 浮动按钮 */
.floating-btn {
  position: fixed;
  bottom: 80px;
  right: 20px;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  box-shadow: 0 4px 12px rgba(106, 17, 203, 0.3);
  z-index: 99;
}

.floating-btn:active {
  transform: scale(0.95);
}
</style>
