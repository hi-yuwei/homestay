<template>
    <view class="order-page">
        <view class="tab-bar">
            <view v-for="(tab, index) in tabs" :key="index" class="tab-item" :class="{ active: currentTab === tab }" @click="switchTab(tab)">
                {{ tab }}
            </view>
        </view>

        <!-- 订单列表 -->
        <scroll-view scroll-y class="order-list">
            <view v-for="order in orders" :key="order.id" class="order-item">
                <!-- 时间与状态 -->
                <view class="order-header">
                    <text class="time">{{ new Date().toISOString().split('T')[0] }}</text>
                    <!-- <text :class="['status', getStatusClass(order.status)]">{{ order.status }}</text> -->
                </view>

                <!-- 商品列表 -->
                <view class="goods-list">
                    <view class="goods-item">
                        <image :src="order.image" class="goods-image" mode="aspectFill" />
                        <view class="goods-info">
                            <view>
                                <text class="goods-name">{{ order.title }}</text>
                                <text class="goods-quantity">x{{ order.quantity }}</text>
                            </view>

                            <text class="goods-price">¥{{ order.price }}</text>
                        </view>
                    </view>
                </view>

                <!-- 总价 -->
                <view class="total"> 共 {{ order.quantity }} 件商品 实付款 ¥{{ order.price * order.quantity }} </view>

                <!-- 操作按钮 -->
                <!--               <view class="action-btns">
                    <button v-if="order.status === '待配送'" class="refund-btn" @click="applyRefund(order.id)">申请退款</button>
                </view> -->
            </view>
        </scroll-view>
    </view>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { onLoad, onShow } from '@dcloudio/uni-app'

// 模拟订单数据 - 替换为台州临海土特产
/* const orders = [
    {
        id: '1',
        time: '2025-08-27 02:42:49',
        // status: '待配送',
        items: [
            {
                image: '/static/images/yymj.jpg',
                name: '临海蜜桔',
                quantity: 3,
                price: 25.0
            }
        ],
        quantity: 3,
        totalAmount: 25.0,
        actualPay: 20.0
    }
] */

const orders = ref([])

// 标签页
const tabs = ['全部', '待付款', '待收货', '售后']
const currentTab = ref('全部')

// 过滤订单
const filteredOrders = computed(() => {
    if (currentTab.value === '全部') return orders
    return orders.filter(order => order.status === currentTab.value)
})

// 切换标签
const switchTab = tab => {
    currentTab.value = tab
}

// 获取状态样式类
const getStatusClass = (status: string) => {
    switch (status) {
        case '待配送':
            return 'pending'
        case '已取消':
            return 'canceled'
        case '已取货':
            return 'received'
        default:
            return ''
    }
}

// 申请退款
const applyRefund = (orderId: string) => {
    uni.showToast({
        title: `申请退款成功！订单ID: ${orderId}`,
        icon: 'success'
    })
}

onShow(() => {
    let orderInfo = JSON.parse(uni.getStorageSync('order') || '[]')

    orders.value = orderInfo
    console.log(orderInfo)
})

// 页面加载时获取URL参数
onLoad(options => {
    if (options && options.type) {
        // 根据type值映射到对应的标签
        const typeMap = {
            all: '全部',
            pending: '待付款',
            shipping: '待收货',
            afterSales: '售后'
        }

        const tabName = typeMap[options.type]
        if (tabName && tabs.includes(tabName)) {
            currentTab.value = tabName
        }
    }
})
</script>

<style scoped lang="scss">
.order-page {
    background-color: #f8f8f8;
    min-height: 100vh;
}

.nav-bar {
    display: flex;
    align-items: center;
    padding: 20rpx 30rpx;
    background-color: #fff;
    border-bottom: 1px solid #eee;
    position: relative;

    .back-btn {
        font-size: 40rpx;
        margin-right: 20rpx;
    }

    .title {
        font-size: 36rpx;
        font-weight: bold;
        color: #333;
        flex: 1;
        text-align: center;
    }
}

.tab-bar {
    display: flex;
    background-color: #fff;
    border-bottom: 1px solid #eee;

    .tab-item {
        flex: 1;
        padding: 20rpx 0;
        text-align: center;
        font-size: 28rpx;
        color: #666;
        transition: color 0.3s;

        &.active {
            color: #fcc600;
            border-bottom: 4rpx solid #fcc600;
        }
    }
}

.order-list {
    height: calc(100vh - 120rpx);

    background-color: #f8f8f8;
}

.order-item {
    background-color: #fff;
    border-radius: 12rpx;
    margin-bottom: 20rpx;
    padding: 20rpx;
    box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.05);

    .order-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20rpx;

        .time {
            font-size: 28rpx;
            color: #333;
        }

        .status {
            font-size: 26rpx;
            padding: 4rpx 12rpx;
            border-radius: 12rpx;
            white-space: nowrap;
        }

        .pending {
            color: #007aff;
            background-color: #e6f3ff;
        }

        .canceled {
            color: #ff3b30;
            background-color: #ffeaea;
        }

        .received {
            color: #58d368;
            background-color: #e6ffe6;
        }
    }

    .goods-list {
        display: flex;
        flex-wrap: wrap;
        gap: 20rpx;
        margin-bottom: 20rpx;

        .goods-item {
            display: flex;
            align-items: center;
            width: 100%;
            margin-bottom: 10rpx;

            .goods-image {
                width: 100rpx;
                height: 100rpx;
                border-radius: 8rpx;
                object-fit: cover;
            }

            .goods-info {
                margin-left: 16rpx;
                flex: 1;

                display: flex;
                justify-content: space-between;
                .goods-name {
                    font-size: 28rpx;
                    color: #333;
                }

                .goods-quantity {
                    font-size: 24rpx;
                    color: #999;
                }

                .goods-price {
                    font-size: 26rpx;
                    color: #ff3b30;
                    margin-top: 4rpx;
                }
            }
        }
    }

    .total {
        text-align: right;
        font-size: 26rpx;
        color: #333;
        margin-bottom: 20rpx;
    }

    .action-btns {
        display: flex;
        justify-content: flex-end;

        .refund-btn {
            background-color: #ff3b30;
            color: #fff;
            border: none;
            border-radius: 20rpx;
            padding: 10rpx 24rpx;
            font-size: 26rpx;
            margin-right: 20rpx;
        }
    }
}
</style>
