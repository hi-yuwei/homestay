<template>
    <view class="product-filter-page">
        <!-- 搜索框 -->
        <view class="search-bar">
            <image src="/static/icons/search.png" class="search-icon" />
            <input v-model="keyword" type="text" placeholder="请输入关键字" class="search-input" />
        </view>

        <!-- 排序标签 -->
        <view class="sort-tabs">
            <text class="tab-item active" @click="changeSort('综合')">综合</text>
            <text class="tab-item" @click="changeSort('价格')">价格</text>
        </view>

        <!-- 商品列表 -->
        <scroll-view class="product-list" scroll-y="true" :style="{ height: 'calc(100vh - 200rpx)' }">
            <view v-for="(item, index) in productList" :key="index" class="product-item">
                <image :src="item.image" class="product-image" mode="aspectFill" />
                <view class="product-info">
                    <text class="product-title">{{ item.title }}</text>
                    <view class="price-wrapper">
                        <text class="price">¥{{ item.price }}</text>
                        <button class="add-cart-btn" @click="addToCart(item)">
                            <image src="/static/icons/cart.png" class="cart-icon" />
                        </button>
                    </view>
                </view>
            </view>

            <!-- 加载更多提示 -->
            <view v-if="!loading && productList.length > 0" class="load-more"> —— 已经到底了 —— </view>
        </scroll-view>
    </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

// 数据模型
const keyword = ref('')
const sortType = ref<'综合' | '价格'>('综合')
const loading = ref(false)
const productList = ref([
    {
        id: 1,
        image: '/static/images/hot-spring.jpg',
        title: '温泉酒店度假村',
        price: 480
    }
])

// 切换排序
const changeSort = (type: '综合' | '价格') => {
    sortType.value = type
    // 可在此处添加排序逻辑
}

// 打开搜索
const openSearch = () => {
    uni.navigateTo({
        url: '/pages/search/search'
    })
}

// 添加到购物车
const addToCart = (item: any) => {
    uni.showToast({
        title: '已加入购物车',
        icon: 'success'
    })
}

onLoad(options => {
    if (options && options.title) {
        // 设置页面标题
        uni.setNavigationBarTitle({
            title: options.title
        })
    }
})
</script>

<style scoped lang="scss">
.product-filter-page {
    background-color: #f5f5f5;
    min-height: 100vh;
}

.header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20rpx 30rpx;
    background-color: white;
    border-bottom: 1rpx solid #eee;

    .back-btn {
        margin-right: 20rpx;
    }

    .back-icon {
        width: 24rpx;
        height: 24rpx;
    }

    .title {
        font-size: 36rpx;
        font-weight: bold;
    }

    .right-actions {
        display: flex;
        gap: 20rpx;
        align-items: center;

        .more-icon,
        .search-icon {
            width: 24rpx;
            height: 24rpx;
        }
    }
}

.search-bar {
    padding: 20rpx 30rpx;
    background-color: white;
    border-bottom: 1rpx solid #eee;

    .search-icon {
        width: 20rpx;
        height: 20rpx;
        margin-left: 20rpx;
    }

    .search-input {
        flex: 1;
        font-size: 28rpx;
        border: none;
        outline: none;
        background-color: transparent;
    }
}

.sort-tabs {
    display: flex;
    justify-content: space-around;
    padding: 20rpx 0;
    background-color: white;
    border-bottom: 1rpx solid #eee;

    .tab-item {
        font-size: 28rpx;
        color: #666;
        padding: 10rpx 20rpx;
        border-radius: 10rpx;
        transition: all 0.3s;

        &.active {
            color: #ffc107;
            font-weight: bold;
        }
    }
}

.product-list {
    background-color: white;
    padding: 20rpx;
}

.product-item {
    display: flex;
    background-color: white;
    border-radius: 10rpx;
    box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
    margin-bottom: 20rpx;
    overflow: hidden;

    .product-image {
        width: 200rpx;
        height: 200rpx;
    }

    .product-info {
        flex: 1;
        padding: 20rpx;
        display: flex;
        flex-direction: column;
        justify-content: space-between;

        .product-title {
            font-size: 32rpx;
            color: #333;
            line-height: 1.4;
        }

        .price-wrapper {
            display: flex;
            justify-content: space-between;
            align-items: center;

            .price {
                font-size: 36rpx;
                color: #ffc107;
                font-weight: bold;
            }

            .add-cart-btn {
                background-color: transparent;
                border: none;
                padding: 0;
                margin: 0;
                width: 40rpx;
                height: 40rpx;

                .cart-icon {
                    width: 40rpx;
                    height: 40rpx;
                }
            }
        }
    }
}

.load-more {
    text-align: center;
    color: #999;
    font-size: 28rpx;
    padding: 40rpx 0;
}

.sidebar-ad {
    position: fixed;
    left: 20rpx;
    top: 300rpx;
    width: 160rpx;
    background-color: #2d3748;
    color: white;
    padding: 20rpx;
    border-radius: 10rpx;
    z-index: 999;

    .ad-image {
        width: 40rpx;
        height: 40rpx;
        margin-bottom: 10rpx;
    }

    .ad-text {
        font-size: 28rpx;
        font-weight: bold;
    }

    .ad-subtext {
        font-size: 24rpx;
        margin: 10rpx 0;
    }

    .arrow-icon {
        width: 20rpx;
        height: 20rpx;
    }
}
</style>
