<template>
  <view class="container">
    <view class="type-tabs">
      <view class="tab active">支出</view>
      <view class="tab">收入</view>
      <view class="tab">转账</view>
    </view>

    <view class="amount-display">
      <text class="currency">¥</text>
      <text class="value">{{ amount || '-' }}</text>
    </view>

    <view class="category-grid">
      <view class="category-item selected">
        <view class="icon-circle">
          <text>🍽</text>
        </view>
        <text class="name">餐饮</text>
      </view>
      <view class="category-item">
        <view class="icon-circle">
          <text>🚌</text>
        </view>
        <text class="name">交通</text>
      </view>
      <view class="category-item">
        <view class="icon-circle">
          <text>🛍</text>
        </view>
        <text class="name">购物</text>
      </view>
      <view class="category-item">
        <view class="icon-circle">
          <text>📱</text>
        </view>
        <text class="name">通讯</text>
      </view>
       <view class="category-item">
        <view class="icon-circle">
          <text>🏠</text>
        </view>
        <text class="name">住房</text>
      </view>
       <view class="category-item">
        <view class="icon-circle">
          <text>💊</text>
        </view>
        <text class="name">医疗</text>
      </view>
      <!-- Add more categories as needed -->
    </view>

    <view class="input-panel">
      <view class="options-row">
        <view class="option">
           <text>备注</text>
           <input type="text" placeholder="点击写备注" class="remark-input" />
        </view>
        <view class="option">
           <text>日期</text>
           <text class="date-value">今天</text>
        </view>
      </view>

      <view class="keypad">
        <view class="keys-area">
          <view class="row">
            <view class="key" @click="appendNumber('1')">1</view>
            <view class="key" @click="appendNumber('2')">2</view>
            <view class="key" @click="appendNumber('3')">3</view>
          </view>
          <view class="row">
            <view class="key" @click="appendNumber('4')">4</view>
            <view class="key" @click="appendNumber('5')">5</view>
            <view class="key" @click="appendNumber('6')">6</view>
          </view>
          <view class="row">
            <view class="key" @click="appendNumber('7')">7</view>
            <view class="key" @click="appendNumber('8')">8</view>
            <view class="key" @click="appendNumber('9')">9</view>
          </view>
           <view class="row">
            <view class="key" @click="appendNumber('.')">.</view>
            <view class="key" @click="appendNumber('0')">0</view>
            <view class="key" @click="deleteNumber">🔙</view>
          </view>
        </view>
        <view class="action-area">
           <view class="key action-key">+</view>
           <view class="key action-key">-</view>
           <view class="key confirm-btn">确认</view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue';

const amount = ref('');

const appendNumber = (num) => {
  if (num === '.' && amount.value.includes('.')) return;
  amount.value += num;
};

const deleteNumber = () => {
  amount.value = amount.value.slice(0, -1);
};
</script>

<style lang="scss">
.container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background-color: #fff;
}

.type-tabs {
  display: flex;
  justify-content: center;
  padding: 10px 0;
  
  .tab {
    padding: 8px 20px;
    font-size: 16px;
    color: #666;
    
    &.active {
      color: #333;
      font-weight: bold;
      border-bottom: 2px solid #5d9cec;
    }
  }
}

.amount-display {
  padding: 20px;
  display: flex;
  align-items: center;
  font-size: 36px;
  font-weight: bold;
  border-bottom: 1px solid #f0f0f0;
  
  .currency {
    margin-right: 10px;
  }
}

.category-grid {
  flex: 1;
  display: flex;
  flex-wrap: wrap;
  padding: 20px;
  overflow-y: auto;
  
  .category-item {
    width: 25%;
    display: flex;
    flex-direction: column;
    align-items: center;
    margin-bottom: 20px;
    
    .icon-circle {
      width: 48px;
      height: 48px;
      background: #f5f5f5;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 8px;
      font-size: 24px;
    }
    
    &.selected .icon-circle {
      background: #e3f2fd;
      color: #2196f3;
    }
    
    .name {
      font-size: 12px;
      color: #666;
    }
  }
}

.input-panel {
  background: #f9f9f9;
  
  .options-row {
    display: flex;
    justify-content: space-between;
    padding: 10px 20px;
    border-bottom: 1px solid #eee;
    
    .option {
      display: flex;
      align-items: center;
      font-size: 14px;
      color: #666;
      
      .remark-input {
        margin-left: 10px;
        font-size: 14px;
      }
      
      .date-value {
        margin-left: 10px;
      }
    }
  }
}

.keypad {
  display: flex;
  height: 240px;
  
  .keys-area {
    flex: 3;
    display: flex;
    flex-direction: column;
    
    .row {
      flex: 1;
      display: flex;
      
      .key {
        flex: 1;
        display: flex;
        align-items: center;
        justify-content: center;
        border-right: 1px solid #eee;
        border-top: 1px solid #eee;
        font-size: 20px;
        background: #fff;
        
        &:active {
          background: #f0f0f0;
        }
      }
    }
  }
  
  .action-area {
    flex: 1;
    display: flex;
    flex-direction: column;
    
    .key {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      border-top: 1px solid #eee;
      background: #fff;
    }
    
    .confirm-btn {
      flex: 2;
      background: #5d9cec;
      color: #fff;
    }
  }
}
</style>

