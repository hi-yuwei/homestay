<template>
    <view class="content">
        <!-- 头部区域 -->
        <view class="header">
            <view class="user-info">
                <text class="greeting">Hi，{{ userName }}</text>
                <image :src="avatar" class="avatar" @click="onEditProfile" />
            </view>

            <!-- 余额、优惠券、积分 -->
            <!--             <view class="stats">
                <view class="stat-item">
                    <text class="value">{{ balance }}</text>
                    <text class="label">余额</text>
                </view>
                <view class="stat-item">
                    <text class="value">{{ coupons }}</text>
                    <text class="label">优惠券</text>
                </view>
                <view class="stat-item">
                    <text class="value">{{ points }}</text>
                    <text class="label">积分</text>
                </view>
            </view> -->
        </view>

        <!-- 订单快捷入口 -->
        <view class="order-tabs">
            <navigator url="/pages_mine/order/list/index?type=all" class="tab-item">
                <view>
                    <image
                        class="icon"
                        src="data:image/png;base64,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"
                    />
                </view>

                <text>全部订单</text>
            </navigator>

            <navigator url="/pages_mine/order/list/index?type=pending" class="tab-item">
                <view>
                    <image src="@/static/images/waitpay.png" class="icon" />
                </view>
                <text>待使用</text>
            </navigator>

            <navigator url="/pages_mine/order/list/index?type=pending" class="tab-item">
                <view>
                    <image src="@/static/images/waitpay.png" class="icon" />
                </view>
                <text>已完成</text>
            </navigator>

            <navigator url="/pages_mine/order/list/index?type=shipping" class="tab-item">
                <view>
                    <image src="@/static/images/daishouhuo.png" class="icon" />
                </view>
                <text>已取消</text>
            </navigator>

            <!--             <navigator url="/pages/order/pending-evaluate" class="tab-item">
                <image src="/static/icons/evaluate.png" class="icon" />
                <text>待评价</text>
            </navigator> -->

            <!--             <navigator url="/pages_mine/order/list/index?type=afterSales" class="tab-item">
                <view>
                    <image src="@/static/images/shouhou.png" class="icon" />
                </view>
                <text>售后</text>
            </navigator> -->
        </view>

        <!-- 功能列表 -->
        <!--         <view class="function-list">
            <navigator url="/pages_mine/address/list/index" class="list-item">
                <image
                    class="item-icon"
                    src="data:image/png;base64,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"
                    draggable="false"
                />
                <text>地址管理</text>
            </navigator>

            <navigator url="/pages/coupon/my-coupons" class="list-item">
                <image
                    class="item-icon"
                    src="data:image/png;base64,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"
                    draggable="false"
                />
                <text>我的收藏</text>
            </navigator>
              <navigator url="/pages/coupon/my-coupons" class="list-item">
                <image
                    class="item-icon"
                    src="data:image/png;base64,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"
                    draggable="false"
                />
                <text>关注公众号</text>
            </navigator>
            <navigator url="/pages_mine/about/index" class="list-item">
                <image
                    class="item-icon"
                    src="data:image/png;base64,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"
                    draggable="false"
                />
                <text>关于</text>
            </navigator>
        </view> -->

        <!-- 底部导航栏（由 uniapp 自动处理） -->
        <view class="footer-placeholder"></view>
    </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 用户数据
const userName = ref('Shiny')
const avatar = ref('/static/images/default-avatar.png')
const balance = ref(427.9)
const coupons = ref(14)
const points = ref(63)

const onEditProfile = () => {
    uni.navigateTo({
        url: '/pages_mine/profile-info/index'
    })
}
</script>

<style scoped lang="scss">
.content {
    background-color: #f5f5f5;
    min-height: 100vh;
}

.header {
    background: linear-gradient(135deg, #ffa000, #fcc600);
    color: white;
    padding: 180rpx 40rpx 30rpx;
    border-bottom-left-radius: 20rpx;
    border-bottom-right-radius: 20rpx;

    .user-info {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 30rpx;

        .greeting {
            font-size: 36rpx;
            font-weight: bold;
        }

        .avatar {
            width: 100rpx;
            height: 100rpx;
            border-radius: 50%;
            background-color: #fff;
            margin-right: 20rpx;
        }

        .edit-btn {
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            padding: 10rpx 20rpx;
            font-size: 24rpx;
            border-radius: 10rpx;
        }
    }

    .stats {
        display: flex;
        justify-content: space-around;
        margin-top: 20rpx;

        .stat-item {
            text-align: center;

            .value {
                font-size: 32rpx;
                font-weight: bold;
            }

            .label {
                font-size: 24rpx;
                opacity: 0.8;
            }
        }
    }
}

.order-tabs {
    display: flex;
    background-color: white;
    padding: 20rpx 0;
    margin: 20rpx 30rpx;
    border-radius: 10rpx;
    box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);

    .tab-item {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
        padding: 20rpx 0;
        border-right: 1rpx solid #eee;

        &:last-child {
            border-right: none;
        }

        .icon {
            width: 40rpx;
            height: 40rpx;
            margin-bottom: 10rpx;
        }

        text {
            font-size: 26rpx;
            color: #333;
        }
    }
}

.promotion-banner {
    margin: 20rpx 30rpx;
    border-radius: 10rpx;
    overflow: hidden;
    position: relative;

    .banner-img {
        width: 100%;
        height: 160rpx;
    }

    .btn-claim {
        position: absolute;
        bottom: 20rpx;
        left: 30rpx;
        background-color: #8b4513;
        color: white;
        border-radius: 20rpx;
        padding: 10rpx 20rpx;
        font-size: 26rpx;
    }
}

.function-list {
    margin: 20rpx 30rpx;
    background-color: white;
    border-radius: 10rpx;
    padding: 20rpx 0;

    .list-item {
        display: flex;
        align-items: center;
        padding: 20rpx 30rpx;
        border-bottom: 1rpx solid #eee;

        &:last-child {
            border-bottom: none;
        }

        .item-icon {
            width: 40rpx;
            height: 40rpx;
            margin-right: 20rpx;
        }

        text {
            font-size: 28rpx;
            color: #333;
        }
    }
}

.footer-placeholder {
    height: 100rpx;
}
</style>
