<template>
  <view class="container">
    <view class="period-tabs">
      <view class="tab active">本月</view>
      <view class="tab">本年</view>
      <view class="tab">自定义</view>
    </view>

    <view class="chart-section">
      <view class="chart-title">支出分类占比</view>
      <view class="pie-chart-wrapper">
        <!-- CSS-based simple pie chart -->
        <view class="pie-chart"></view>
        <view class="chart-legend">
          <view class="legend-item">
             <view class="dot food"></view>
             <text>餐饮 25%</text>
          </view>
          <view class="legend-item">
             <view class="dot rent"></view>
             <text>房租 30%</text>
          </view>
           <view class="legend-item">
             <view class="dot shopping"></view>
             <text>购物 15%</text>
          </view>
        </view>
      </view>
    </view>
    
    <view class="chart-section">
       <view class="chart-title">支出/收入趋势</view>
       <view class="line-chart-placeholder">
         <text>趋势图区域</text>
       </view>
    </view>

    <view class="breakdown-list">
      <view class="list-title">分类明细</view>
      <view class="breakdown-item">
        <view class="left">
           <view class="icon-circle food">🍽</view>
           <text class="name">餐饮</text>
        </view>
        <view class="right">
          <text class="amount">¥3200</text>
          <view class="progress-bar">
            <view class="progress" style="width: 25%"></view>
          </view>
        </view>
      </view>
       <view class="breakdown-item">
        <view class="left">
           <view class="icon-circle rent">🏠</view>
           <text class="name">房租</text>
        </view>
        <view class="right">
          <text class="amount">¥2500</text>
          <view class="progress-bar">
            <view class="progress" style="width: 20%"></view>
          </view>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
</script>

<style lang="scss">
.container {
  padding: 10px;
  background-color: #f5f7fa;
  min-height: 100vh;
}

.period-tabs {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
  
  .tab {
    padding: 6px 16px;
    background: #fff;
    margin: 0 5px;
    border-radius: 20px;
    font-size: 14px;
    color: #666;
    
    &.active {
      background: #333;
      color: #fff;
    }
  }
}

.chart-section {
  background: #fff;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 15px;
  
  .chart-title {
    font-size: 14px;
    color: #666;
    margin-bottom: 15px;
  }
  
  .pie-chart-wrapper {
    display: flex;
    align-items: center;
    justify-content: space-around;
    
    .pie-chart {
      width: 120px;
      height: 120px;
      border-radius: 50%;
      background: conic-gradient(
        #2196f3 0% 25%, 
        #4caf50 25% 55%, 
        #e91e63 55% 70%, 
        #f0f0f0 70% 100%
      );
    }
    
    .chart-legend {
      .legend-item {
        display: flex;
        align-items: center;
        margin-bottom: 8px;
        font-size: 12px;
        color: #666;
        
        .dot {
          width: 8px;
          height: 8px;
          border-radius: 50%;
          margin-right: 6px;
          
          &.food { background: #2196f3; }
          &.rent { background: #4caf50; }
          &.shopping { background: #e91e63; }
        }
      }
    }
  }
  
  .line-chart-placeholder {
    height: 150px;
    background: #f9f9f9;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 8px;
    color: #ccc;
  }
}

.breakdown-list {
  background: #fff;
  border-radius: 12px;
  padding: 15px;
  
  .list-title {
    font-size: 14px;
    color: #666;
    margin-bottom: 15px;
  }
  
  .breakdown-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
    
    .left {
      display: flex;
      align-items: center;
      
      .icon-circle {
        width: 32px;
        height: 32px;
        border-radius: 50%;
        background: #f5f5f5;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 10px;
        font-size: 16px;
        
        &.food { color: #2196f3; background: #e3f2fd; }
        &.rent { color: #4caf50; background: #e8f5e9; }
      }
      
      .name {
        font-size: 14px;
        color: #333;
      }
    }
    
    .right {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      
      .amount {
        font-size: 14px;
        font-weight: bold;
        color: #d9534f;
      }
      
      .progress-bar {
        width: 60px;
        height: 4px;
        background: #f0f0f0;
        border-radius: 2px;
        margin-top: 4px;
        
        .progress {
          height: 100%;
          background: #d9534f;
          border-radius: 2px;
        }
      }
    }
  }
}
</style>

