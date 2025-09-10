<template>
    <view class="theme-container">
        <custom-header> </custom-header>

        <!-- 房源列表 -->
        <view class="list-container">
            <view v-for="(item, index) in list" :key="index" class="item-card" @click="handleToDetails">
                <image :src="item.cover" mode="aspectFill" class="cover-img"></image>
                <view class="info">
                    <view class="title">{{ item.title }}</view>
                    <view class="address"><image class="icon-address" src="~@/static/images/icon-address.png" />{{ item.address }}</view>

                    <view class="desc">{{ item.desc }}</view>

                    <view class="price">
                        <text class="price-text">¥{{ item.price }}</text>
                    </view>
                </view>
            </view>

            <!-- 加载状态提示 -->
            <view v-if="loading" class="loading">
                <text>加载中...</text>
            </view>
            <view v-else-if="hasMore" class="load-more">
                <text>上拉加载更多</text>
            </view>
            <view v-else class="no-more">
                <text>没有更多了</text>
            </view>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { onReachBottom } from '@dcloudio/uni-app'

// 数据类型定义
interface HomestayItem {
    id: number
    cover: string
    title: string
    desc: string
    price: number
}

const list = ref<HomestayItem[]>([])
const loading = ref(false)
const hasMore = ref(true)
const page = ref(1)
const pageSize = 10

// 模拟获取数据（替换为你的真实 API）
const fetchList = async (pageNum: number) => {
    loading.value = true
    const data: HomestayItem[] = []
    try {
        // 示例：模拟接口请求
        const res = await new Promise<HomestayItem[]>(resolve => {
            setTimeout(() => {
                for (let i = (pageNum - 1) * pageSize + 1; i <= pageNum * pageSize; i++) {
                    data.push({
                        id: i,
                        cover: `/static/images/banner2.jpeg`,
                        title: `台州方特熊出没酒店...`,
                        desc: `超赞房客 | 错峰优惠 | 现代风 | 实拍看房 | 干湿分离 | 5室卫生分`,
                        address: '浙江省杭州市新天地商务中心',
                        price: Math.floor(Math.random() * 200) + 100
                    })
                }
                resolve(data)
            }, 1000)
        })

        if (data.length < pageSize) {
            hasMore.value = false
        }

        list.value.push(...data)
    } catch (error) {
        console.error('加载失败:', error)
    } finally {
        loading.value = false
    }
}

const handleToDetails = () => {
    uni.navigateTo({ url: '/pages_theme/homestay-details/index' })
}

onMounted(() => {
    fetchList(1)
})

onReachBottom(() => {
    if (loading.value || !hasMore.value) return
    page.value++
    fetchList(page.value)
})
</script>

<style scoped lang="scss">
.theme-container {
    background-color: #f8f8f8;
}

.search-bar {
    font-size: 36rpx;
    font-weight: bold;
    margin-bottom: 20rpx;
}

.list-container {
    padding: 20rpx;
    background: white;
    border-radius: 16rpx;
    overflow: hidden;
    box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
}

.item-card {
    display: flex;
    flex-direction: column;
    margin-bottom: 50rpx;
    border-bottom: 1rpx solid #eee;
}

.cover-img {
    width: 100%;
    height: 300rpx;
}

.info {
    padding: 20rpx;

    .title {
        font-size: 32rpx;
        font-weight: 600;
        color: #333;
        line-height: 40rpx;
    }

    .desc {
        font-size: 24rpx;
        color: #666;
        margin: 20rpx 0 10rpx;
        line-height: 30rpx;
    }

    .address {
        display: flex;
        align-items: center;
        margin-top: 20rpx;
        position: relative;
        .icon-address {
            display: inline-block;
            width: 30rpx;
            height: 30rpx;
            margin-right: 10rpx;
        }
    }

    .price {
        margin: 10rpx 0;
        display: flex;
        justify-content: flex-end;
        align-items: center;
        gap: 10rpx;
    }

    .price-text {
        font-size: 36rpx;
        color: #e64340;
        font-weight: bold;
    }
}

.tag {
    font-size: 24rpx;
    color: #999;
}

.loading,
.load-more,
.no-more {
    text-align: center;
    padding: 30rpx;
    font-size: 28rpx;
    color: #999;
}
</style>
