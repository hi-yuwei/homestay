<template>
    <view class="address-list">
        <view v-for="(address, index) in addresses" :key="index" class="address-item">
            <view class="address-header">
                <text class="address-name">{{ address.name }}</text>
                <text class="edit-btn" @click="handleEdit(index)">编辑</text>
            </view>
            <view class="address-detail">
                <text>{{ address.province }} {{ address.city }} {{ address.district }}</text>
            </view>
            <view class="address-contact">
                <text>{{ address.contactName }} {{ address.phone }}</text>
            </view>
            <view v-if="address.isDefault" class="default-tag">
                <text>默认</text>
            </view>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 地址数据
const addresses = ref([
    {
        name: 'shiny',
        province: '浙江省',
        city: '杭州市',
        district: '上城区新天地',
        contactName: 'shiny',
        phone: '15555533333',
        isDefault: true
    }
])

// 编辑地址处理函数
const handleEdit = (index: number) => {
    console.log('编辑地址:', index)
    // 这里可以跳转到编辑页面或弹出编辑对话框
}
</script>

<style scoped lang="scss">
.address-list {
    background-color: #f8f8f8;
}

.address-item {
    background-color: #fff;
    padding: 20rpx;
    margin-bottom: 10rpx;
    border-radius: 8rpx;
    box-shadow: 0 2rpx 4rpx rgba(0, 0, 0, 0.1);

    &:last-child {
        margin-bottom: 0;
    }
}

.address-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10rpx;

    .address-name {
        font-size: 32rpx;
        font-weight: bold;
        color: #333;
    }

    .edit-btn {
        font-size: 24rpx;
        color: #fcc600;
        text-decoration: underline;
    }
}

.address-detail {
    font-size: 28rpx;
    color: #666;
    margin-bottom: 10rpx;
}

.address-contact {
    font-size: 28rpx;
    color: #333;
    margin-bottom: 10rpx;
}

.default-tag {
    display: inline-block;
    padding: 4rpx 12rpx;
    background-color: #fcc600;
    color: #fff;
    font-size: 24rpx;
    border-radius: 4rpx;
}
</style>
