<template>
    <view class="article-detail">
        <!-- 页面头部 -->
        <view class="header">
            <text class="title">{{ article.title }}</text>
            <view>
                <text class="time">{{ article.time }}</text>
            </view>
        </view>

        <!-- 文章内容 - 使用rich-text组件渲染富文本 -->
        <view class="content">
            <rich-text :nodes="article.content" />
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { onLoad, onShareAppMessage, onShareTimeline } from '@dcloudio/uni-app'

// 定义文章数据结构
interface Article {
    title: string
    time: string
    content: string // 富文本HTML字符串
}

const article = ref<Article>({
    title: '',
    time: '',
    content: ''
})

onShareAppMessage({})

onShareTimeline({})

// 获取URL参数并解析文章内容
onLoad(options => {
    // 从URL参数中获取文章数据

    const articleData = decodeURIComponent(options.articleData)

    if (articleData) {
        try {
            // 解析JSON格式的文章数据
            const parsedData = JSON.parse(articleData)

            // 设置标题和时间
            article.value.title = parsedData.title || ''
            article.value.time = parsedData.time || ''

            // 设置富文本内容
            article.value.content = parsedData.content || ''

            uni.setNavigationBarTitle({
                title: article.value.title
            })
        } catch (error) {
            console.error('解析文章数据失败:', error)
        }
    }
})
</script>

<style scoped lang="scss">
.article-detail {
    background-color: #f8f8f8;
    font-size: 14px;
    padding: 20rpx;
}

.header {
    margin-bottom: 30rpx;
}

.title {
    font-size: 36rpx;
    font-weight: bold;
    color: #333;
    line-height: 1.5;
    margin-bottom: 16rpx;
}

.time {
    font-size: 24rpx;
    color: #999;
}

.content {
    background-color: white;
    border-radius: 12rpx;
    padding: 20rpx;
    margin-bottom: 30rpx;
}

/* rich-text样式 */
.rich-text {
    line-height: 1.8;
    color: #555;
}

.rich-text p {
    margin-bottom: 24rpx;
}

.rich-text strong {
    font-weight: bold;
}

.rich-text em {
    font-style: italic;
}

.rich-text img {
    max-width: 100%;
    height: auto;
    border-radius: 8rpx;
    margin: 16rpx 0;
}

.share-container {
    display: flex;
    justify-content: center;
    margin-top: 20rpx;
}

.share-btn {
    width: 100%;
    padding: 24rpx;
    background-color: #ffcc00;
    color: #333;
    font-size: 32rpx;
    border-radius: 12rpx;
    border: none;
    display: flex;
    align-items: center;
    justify-content: center;
}

.share-icon {
    margin-right: 12rpx;
    font-size: 32rpx;
}

.share-text {
    font-size: 32rpx;
}
</style>
