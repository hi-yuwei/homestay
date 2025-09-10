<template>
    <view class="cart-page">
        <!-- 空购物车状态 -->
        <view v-if="cartItems.length === 0" class="empty-cart">
            <text class="empty-text">暂无商品、快去添加吧</text>
            <button type="button" class="to-cart-btn" @click="toBuy">去添加商品</button>
        </view>

        <!-- 商品列表 -->
        <scroll-view class="cart-list" scroll-y>
            <view v-for="(item, index) in cartItems" :key="index" class="cart-item">
                <!-- 选择框 -->
                <view class="checkbox" @click="toggleSelect(index)">
                    <image v-if="item.selected" src="/static/images/checked.png" class="check-icon" />
                    <image v-else src="/static/images/unchecked.png" class="check-icon" />
                </view>

                <!-- 商品信息 -->
                <view class="product-info">
                    <!-- 商品图片 -->
                    <image :src="item.image" class="product-image" mode="aspectFill" />

                    <!-- 商品详情 -->
                    <view class="product-details">
                        <text class="product-name">{{ item.title }}</text>
                        <view class="price-info">
                            <text class="current-price">¥{{ item.price }}</text>
                            <!-- <text class="original-price">¥{{ item.originalPrice }}</text> -->
                        </view>
                    </view>
                </view>

                <!-- 数量控制 - 放在右边 -->
                <view class="quantity-control-right">
                    <view class="minus-btn" @click="decreaseQuantity(index)">-</view>
                    <text class="quantity">{{ item.quantity }}</text>
                    <view class="plus-btn" @click="increaseQuantity(index)">+</view>
                </view>

                <!-- 删除按钮 -->
                <view class="delete-btn" @click="deleteItem(index)">
                    <image src="/static/images/delete.png" class="delete-icon" />
                </view>
            </view>
        </scroll-view>

        <!-- 底部结算栏 -->
        <view class="bottom-bar">
            <!-- 全选 -->
            <view class="select-all" @click="toggleAllSelect">
                <image v-if="allSelected" src="/static/images/checked.png" class="check-icon" />
                <image v-else src="/static/images/unchecked.png" class="check-icon" />
                <text class="select-text">全选</text>
            </view>

            <!-- 总计信息 -->
            <view class="total-info">
                <text class="total-label">总计</text>
                <text class="total-price">¥{{ totalPrice }}</text>
                <!-- <text class="discount-info">已优惠：{{ discountAmount }}元</text> -->
            </view>

            <!-- 提交订单按钮 -->

            <button class="submit-btn" @click="submitOrder" :disabled="!hasSelectedItems">提交订单</button>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import { onLoad, onShow } from '@dcloudio/uni-app'

const cartItems = ref([])

// 计算总价格
const totalPrice = computed(() => {
    return cartItems.value.filter(item => item.selected).reduce((sum, item) => sum + item.price * item.quantity, 0)
})

// 计算优惠金额
const discountAmount = computed(() => {
    return cartItems.value.filter(item => item.selected).reduce((sum, item) => sum + (item.originalPrice - item.price) * item.quantity, 0)
})

// 计算已选商品数量
const hasSelectedItems = computed(() => {
    return cartItems.value.some(item => item.selected)
})

// 全选状态
const allSelected = computed(() => {
    console.log(cartItems.value.every(item => item.selected))

    return cartItems.value.length > 0 && cartItems.value.every(item => item.selected)
})

// 切换单个商品选择状态
const toggleSelect = (index: number) => {
    cartItems.value[index].selected = !cartItems.value[index].selected
}

// 切换全选状态
const toggleAllSelect = () => {
    const isSelected = allSelected.value
    cartItems.value.forEach(item => {
        item.selected = !isSelected
    })
}

// 增加商品数量
const increaseQuantity = (index: number) => {
    cartItems.value[index].quantity++
}

// 减少商品数量
const decreaseQuantity = (index: number) => {
    if (cartItems.value[index].quantity > 1) {
        cartItems.value[index].quantity--
    }
}

// 删除商品
const deleteItem = (index: number) => {
    uni.showModal({
        title: '提示',
        content: '确定要删除该商品吗？',
        success: res => {
            if (res.confirm) {
                cartItems.value.splice(index, 1)
            }
        }
    })
}

const toBuy = () => {
    uni.switchTab({
        url: '/pages/theme/theme'
    })
}

// 提交订单
const submitOrder = () => {
    const selectedItems = cartItems.value.filter(item => item.selected)
    if (selectedItems.length === 0) {
        uni.showToast({
            title: '请先选择商品',
            icon: 'none'
        })
        return
    }

    uni.showToast({
        title: '提交成功，请前往订单列表查看',
        icon: 'none'
    })

    uni.removeStorageSync('goodsInfo')
    let existOrder = JSON.parse(uni.getStorageSync('order') || '[]')

    let [item] = selectedItems

    existOrder.push(item)
    uni.setStorageSync('order', JSON.stringify(existOrder))

    uni.switchTab({
        url: '/pages/mine/mine'
    })
}

onShow(() => {
    if (uni.getStorageSync('goodsInfo')) {
        let goodsInfo = JSON.parse(uni.getStorageSync('goodsInfo') || '{}')
        cartItems.value = [goodsInfo]
    }
})

onLoad(() => {
    console.log('onLoad')
})
</script>

<style scoped lang="scss">
.cart-page {
    background-color: #f8f8f8;
    min-height: 100vh;
}

.cart-header {
    padding: 20rpx 0;
    text-align: center;
    font-size: 36rpx;
    font-weight: bold;
    color: #333;
    border-bottom: 1px solid #eee;
}

.cart-list {
    flex: 1;
    background-color: #fff;
}

.cart-item {
    display: flex;
    align-items: center;
    padding: 20rpx;
    border-bottom: 1px solid #eee;
    background-color: #fff;
}

.checkbox {
    width: 40rpx;
    height: 40rpx;
    margin-right: 20rpx;
}

.check-icon {
    width: 40rpx;
    height: 40rpx;
}

.product-info {
    flex: 1;
    display: flex;
    align-items: center;
}

.product-image {
    width: 100rpx;
    height: 100rpx;
    border-radius: 8rpx;
    object-fit: cover;
    margin-right: 20rpx;
}

.product-details {
    flex: 1;
    height: 100rpx;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
}

.product-name {
    font-size: 32rpx;
    color: #333;
}

.price-info {
    display: flex;
    align-items: center;
}

.current-price {
    font-size: 32rpx;
    color: #ff3b30;
    font-weight: bold;
    margin-right: 10rpx;
}

.original-price {
    font-size: 24rpx;
    color: #999;
    text-decoration: line-through;
}

.quantity-control-right {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 120rpx;
    margin-left: auto;
}

.minus-btn,
.plus-btn {
    width: 40rpx;
    height: 40rpx;
    background-color: #f5f5f5;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28rpx;
    color: #333;
    border: none;
}

.plus-btn {
    background-color: #ff3b30;
    color: #fff;
}

.quantity {
    font-size: 28rpx;
    color: #333;
    width: 40rpx;
    text-align: center;
}

.delete-btn {
    width: 40rpx;
    height: 40rpx;
    display: flex;
    align-items: center;
    justify-content: center;
}

.delete-icon {
    width: 24rpx;
    height: 24rpx;
    color: #999;
}

.bottom-bar {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background-color: #fff;
    padding: 20rpx;
    box-shadow: 0 -2rpx 8rpx rgba(0, 0, 0, 0.05);
    display: flex;
    align-items: center;
    justify-content: space-between;
    z-index: 999;
}

.select-all {
    display: flex;
    align-items: center;
    font-size: 28rpx;
    color: #333;
}

.select-text {
    margin-left: 10rpx;
}

.total-info {
    flex: 1;
    text-align: center;
}

.total-label {
    font-size: 24rpx;
    color: #666;
    margin-bottom: 4rpx;
}

.total-price {
    font-size: 32rpx;
    color: #ff3b30;
    font-weight: bold;
}

.discount-info {
    font-size: 24rpx;
    color: #999;
}

.submit-btn {
    width: 200rpx;
    height: 70rpx;
    background-color: #fcc600;
    color: #fff;
    border-radius: 35rpx;
    font-size: 28rpx;
    font-weight: bold;
    border: none;
}

.tab-bar {
    display: flex;
    justify-content: space-around;
    background-color: #fff;
    padding: 10rpx 0;
    border-top: 1px solid #eee;
}

.tab-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    font-size: 24rpx;
    color: #666;
    padding: 10rpx 0;
}

.tab-item.active {
    color: #2ecc71;
}

.tab-icon {
    width: 40rpx;
    height: 40rpx;
    margin-bottom: 8rpx;
}

.badge {
    position: absolute;
    top: -10rpx;
    right: -10rpx;
    width: 24rpx;
    height: 24rpx;
    background-color: #ff3b30;
    color: #fff;
    border-radius: 50%;
    font-size: 18rpx;
    line-height: 24rpx;
    text-align: center;
}

.empty-cart {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 60vh;
    .to-cart-btn {
        margin-top: 40rpx;
        font-size: 28rpx;
        border: 1px solid #fcc600;
        color: #fcc600;
    }
    .empty-text {
        font-size: 32rpx;
        color: #999;
    }
}
</style>
