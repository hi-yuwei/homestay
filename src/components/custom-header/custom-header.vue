<template>
    <view class="custom-header" :style="{ paddingTop: safeAreaInsetTop + 'rpx' }">
        <!-- 返回按钮 -->
        <view v-if="showBack" class="back-btn" @click="onBack">
            <text class="iconfont icon-back">←</text>
        </view>

        <!-- 标题 -->
        <view class="title">{{ title }}</view>

        <!-- 右侧操作按钮 -->
        <view v-if="$slots.right" class="right-slot">
            <slot name="right"></slot>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// 接收 props
const props = defineProps<{
    title?: string
    showBack?: boolean
    backPath?: string
}>()

// 计算是否显示返回按钮
const showBack = computed(() => {
    return props.showBack !== false
})

// 返回事件
const onBack = () => {
    if (props.backPath) {
        uni.navigateTo({ url: props.backPath })
    } else {
        uni.navigateBack()
    }
}

// 获取安全区域顶部高度（单位：rpx）
const safeAreaInsetTop = ref(0)

onMounted(() => {
    const systemInfo = uni.getSystemInfoSync()
    // 将 px 转换为 rpx（1px ≈ 2rpx 在大多数设备上）
    const top = systemInfo.safeAreaInsets?.top || 0
    // 转换为 rpx（假设 1px = 2rpx，实际可根据设计稿调整）
    safeAreaInsetTop.value = Math.ceil(top * 2)
})
</script>

<style scoped>
.custom-header {
    position: relative;
    box-sizing: content-box;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 88rpx;
    padding: 0 30rpx;
    background-color: #ffffff;
    z-index: 999;
}

.back-btn {
    width: 40rpx;
    height: 40rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #333;
    font-size: 36rpx;
}

.title {
    font-size: 36rpx;
    font-weight: bold;
    color: #333;
    text-align: center;
    flex: 1;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
}

.right-slot {
    width: 40rpx;
    height: 40rpx;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #e64340;
    font-size: 36rpx;
}
</style>
