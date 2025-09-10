<template>
    <view class="info-container">
        <view class="info-item">
            <text class="label">版本号</text>
            <text class="value">{{ version }}</text>
        </view>
        <view class="info-item">
            <text class="label">邮箱</text>
            <text class="value">{{ email }}</text>
        </view>
    </view>
</template>

<script setup lang="ts">
// 可以在这里添加数据或逻辑
const version = 'v1.0.0'
const email = 'shinyhz@163.com'
</script>

<style scoped lang="scss">
.info-container {
    padding: 20rpx;
    background-color: #f8f8f8;

    .info-item {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 20rpx 0;
        border-bottom: 1rpx solid #eee;

        &:last-child {
            border-bottom: none;
        }

        .label {
            font-size: 28rpx;
            color: #333;
        }

        .value {
            font-size: 28rpx;
            color: #999;
            text-align: right;
        }
    }
}
</style>
