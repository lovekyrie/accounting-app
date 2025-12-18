<template>
  <view class="container">
    <view class="user-info">
      <view class="avatar">
        <text>👤</text>
      </view>
      <text class="username">用户昵称</text>
    </view>
    
    <view class="menu-list">
      <view class="menu-item">
        <text>账单导出</text>
        <text class="arrow">></text>
      </view>
       <view class="menu-item">
        <text>分类管理</text>
        <text class="arrow">></text>
      </view>
       <view class="menu-item">
        <text>设置</text>
        <text class="arrow">></text>
      </view>
    </view>
  </view>
</template>

<script setup>
</script>

<style lang="scss">
.container {
  padding: 20px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.user-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 0;
  
  .avatar {
    width: 80px;
    height: 80px;
    background: #e0e0e0;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 40px;
    margin-bottom: 10px;
  }
  
  .username {
    font-size: 18px;
    font-weight: bold;
    color: #333;
  }
}

.menu-list {
  background: #fff;
  border-radius: 12px;
  
  .menu-item {
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    border-bottom: 1px solid #f0f0f0;
    font-size: 16px;
    color: #333;
    
    &:last-child {
      border-bottom: none;
    }
    
    .arrow {
      color: #ccc;
    }
  }
}
</style>

