<template>
    <div class="order-confirm-page">
        <!-- 房间信息 -->
        <div class="room-info">
            <div class="room-title">{{ homeSatyName }}</div>
        </div>

        <!-- 优惠信息 -->
        <div class="discount-info">
            <div class="info-header">
                <strong>预订时间</strong>
            </div>
            <div class="top-info">
                <div class="date-range">
                    <span>9月8日 今天</span>
                    <span>-</span>
                    <span>9月9日 明天</span>
                </div>
            </div>
        </div>

        <!-- 入住信息 -->
        <div class="checkin-info">
            <div class="info-header">
                <span>预订人信息</span>
            </div>

            <div class="guest-info">
                <div class="field">
                    <label>联系人:</label>
                    <div class="value">
                        <input class="uni-input" v-model="contacts.name" placeholder="请输入联系人" />
                    </div>
                </div>

                <div class="field">
                    <label>联系手机:</label>
                    <div class="value">
                        <input class="uni-input" v-model="contacts.mobile" type="number" placeholder="请输入联系手机" />
                    </div>
                </div>

                <div class="field">
                    <label>入住人数:</label>
                    <div class="value">
                        <input class="uni-input" v-model="contacts.count" type="number" placeholder="人数" />
                    </div>
                </div>
            </div>
        </div>

        <!-- 支付按钮 -->
        <div class="payment-section" @click="handlePayment">
            <button class="pay-btn">
                <span>立即预订</span>
            </button>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const homeSatyName = ref('')

const contacts = ref({
    name: '',
    mobile: '',
    count: ''
})

function handlePayment() {}

onLoad(options => {
    let { homeSatyName } = options
    homeSatyName.value = homeSatyName
})
</script>

<style scoped>
.order-confirm-page {
    font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
    background-color: #f8f8f8;
    padding: 16px;
}

/* 顶部信息栏样式 */
.top-info {
    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 24rpx 0;
}

.date-range {
    flex: 1;
    display: flex;
    justify-content: space-between;
    gap: 8rpx;
    font-size: 28rpx;
    color: #333;
}

.room-count {
    background-color: #fff;
    border-radius: 16rpx;
    padding: 4rpx 8rpx;
    font-size: 24rpx;
    color: #333;
}

.room-detail {
    font-size: 28rpx;
    color: #666;
    cursor: pointer;
}

/* 房间信息样式 */
.room-info {
    background-color: white;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.room-title {
    font-size: 16px;
    font-weight: 500;
    color: #333;
    margin-bottom: 8px;
}

.room-features {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 12px;
}

.room-features span {
    font-size: 14px;
    color: #666;
}

.action-buttons {
    display: flex;
    gap: 8px;
}

.cancel-btn,
.confirm-btn {
    padding: 8px 16px;
    border-radius: 4px;
    font-size: 14px;
    border: none;
    cursor: pointer;
}

.cancel-btn {
    background-color: #f0f0f0;
    color: #666;
}

.confirm-btn {
    background-color: #fcc600;
    color: white;
}

/* 优惠信息样式 */
.discount-info {
    background-color: #fff;
    border-radius: 8px;
    padding: 12px 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.discount-badge {
    background-color: #ffe8d5;
    border: 1px solid #ff9c3b;
    border-radius: 4px;
    padding: 8px 12px;
    font-size: 14px;
    color: #ff9c3b;
    display: flex;
    align-items: center;
    gap: 4px;
}

/* 入住信息样式 */
.checkin-info {
    background-color: white;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.info-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    font-weight: 600;
}

.info-header span {
    font-size: 16px;
    font-weight: 500;
    color: #333;
}

.room-availability {
    display: flex;
    gap: 8px;
}

.remaining {
    background-color: #ff6a00;
    color: white;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 12px;
}

.room-count {
    color: #666;
    font-size: 14px;
    cursor: pointer;
}

.guest-info {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.field {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 0;
    border-bottom: 1px solid #eee;
}

.field:last-child {
    border-bottom: none;
}

.field label {
    font-size: 14px;
    color: #666;
    width: 80px;
}

.value {
    display: flex;
    align-items: center;
    gap: 8px;
    flex: 1;
}

.value span {
    font-size: 14px;
    color: #333;
}

.delete-btn,
.edit-btn,
.call-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 16px;
    color: #666;
}

.delete-btn:hover {
    color: #ff6a00;
}

.edit-btn:hover {
    color: #007aff;
}

.call-btn:hover {
    color: #007aff;
}

/* 优惠信息样式 */
.promotion-info {
    background-color: white;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.promo-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
}

.promo-header span {
    font-size: 16px;
    font-weight: 500;
    color: #333;
}

.max-discount {
    background-color: #ff6a00;
    color: white;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 14px;
}

.promo-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 0;
    border-bottom: 1px solid #eee;
}

.promo-item:last-child {
    border-bottom: none;
}

.item-label {
    font-size: 14px;
    color: #666;
    width: 100px;
}

.item-value {
    display: flex;
    align-items: center;
    gap: 8px;
    flex: 1;
}

.expand-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 16px;
    color: #666;
}

.checked-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 16px;
    color: #007aff;
}

/* 更多服务样式 */
.more-services {
    background-color: white;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.services-header {
    font-size: 16px;
    font-weight: 500;
    color: #333;
    margin-bottom: 16px;
}

.services-content {
    display: flex;
    justify-content: flex-end;
}

.detail-btn {
    background-color: transparent;
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 8px 16px;
    font-size: 14px;
    color: #666;
    cursor: pointer;
}

/* 支付按钮样式 */
.payment-section {
    text-align: center;
}

.pay-btn {
    width: 100%;
    background-color: #fcc600;
    color: white;
    border: none;
    border-radius: 8px;

    font-size: 18px;
    font-weight: 500;
    cursor: pointer;
    margin-top: 16px;
}

.original-price {
    font-size: 12px;
    color: #fff;
    opacity: 0.8;
    margin-top: 4px;
}
</style>
