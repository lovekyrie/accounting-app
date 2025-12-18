<template>
  <view class="container">
    <view class="header">
      <view class="total-card">
        <view class="title">本月总支出</view>
        <view class="amount">¥12,850</view>
        <view class="month-selector">
          <text>2025年11月</text>
          <text class="arrow">▼</text>
        </view>
      </view>
    </view>

    <view class="daily-list">
      <view class="day-header">
        <text>11月20日</text>
        <text class="daily-total">报销 ¥-</text>
      </view>
      
      <view class="transaction-item">
        <view class="icon-wrapper food">
          <text class="icon">🍴</text>
        </view>
        <view class="content">
          <text class="category">餐厅用餐</text>
        </view>
        <text class="price expense">-320</text>
      </view>

      <view class="transaction-item">
        <view class="icon-wrapper rent">
          <text class="icon">🏠</text>
        </view>
        <view class="content">
          <text class="category">房租</text>
        </view>
        <text class="price expense">-5500</text>
      </view>
      
      <view class="transaction-item">
        <view class="icon-wrapper shopping">
          <text class="icon">🛒</text>
        </view>
        <view class="content">
          <text class="category">购物</text>
        </view>
        <text class="price expense">-1500</text>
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

.header {
  margin-bottom: 20px;
}

.total-card {
  position: relative;
  
  .title {
    font-size: 14px;
    color: #666;
    margin-bottom: 5px;
  }
  
  .amount {
    font-size: 32px;
    font-weight: bold;
    color: #d9534f;
    margin-bottom: 10px;
  }
  
  .month-selector {
    position: absolute;
    right: 0;
    top: 10px;
    background: #fff;
    padding: 4px 8px;
    border-radius: 12px;
    font-size: 12px;
    color: #666;
    display: flex;
    align-items: center;
    
    .arrow {
      margin-left: 4px;
      font-size: 10px;
    }
  }
}

.daily-list {
  background: #fff;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 15px;
  
  .day-header {
    display: flex;
    justify-content: space-between;
    font-size: 12px;
    color: #999;
    margin-bottom: 15px;
  }
}

.transaction-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  
  &:last-child {
    margin-bottom: 0;
  }
  
  .icon-wrapper {
    width: 40px;
    height: 40px;
    border-radius: 50%;
    background: #f0f0f0;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 12px;
    
    &.food { background: #e3f2fd; color: #2196f3; }
    &.rent { background: #e8f5e9; color: #4caf50; }
    &.shopping { background: #fce4ec; color: #e91e63; }
    
    .icon {
      font-size: 20px;
    }
  }
  
  .content {
    flex: 1;
    
    .category {
      font-size: 16px;
      color: #333;
    }
  }
  
  .price {
    font-size: 16px;
    font-weight: bold;
    
    &.expense {
      color: #d9534f;
    }
  }
}
</style>
