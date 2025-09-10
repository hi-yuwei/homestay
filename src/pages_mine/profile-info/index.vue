<template>
    <view class="edit-profile-page">
        <!-- 头部 -->
        <!--         <view class="header">
            <navigator url="/pages/mine/mine" class="back-btn">
                <image src="/static/icons/back.png" class="back-icon" />
            </navigator>
            <text class="title">修改资料</text>
        </view>
 -->
        <!-- 表单内容 -->
        <view class="form-container">
            <!-- 头像 -->
            <view class="form-item">
                <text class="label">头像</text>
                <view class="avatar-wrapper">
                    <image :src="avatar" class="avatar" @click="chooseAvatar" />
                    <text class="upload-text">点击更换</text>
                </view>
            </view>

            <!-- 昵称 -->
            <view class="form-item">
                <text class="label">昵称</text>
                <input v-model="nickname" type="text" placeholder="请输入昵称" class="input-field" />
            </view>

            <!-- 性别 -->
            <view class="form-item">
                <text class="label">性别</text>
                <view class="gender-group">
                    <view class="radio-item" @click="setGender('male')">
                        <radio :checked="gender === 'male'" color="#fcc600" />
                        <text>男</text>
                    </view>
                    <view class="radio-item" @click="setGender('female')">
                        <radio :checked="gender === 'female'" color="#fcc600" />
                        <text>女</text>
                    </view>
                </view>
            </view>

            <!-- 生日 -->
            <view class="form-item">
                <text class="label">生日</text>
                <view class="date-picker" @click="showDatePicker">
                    <text>{{ birthday }}</text>
                    <!-- <image src="/static/icons/right-arrow.png" class="arrow-icon" /> -->
                </view>
            </view>

            <!-- 手机号 -->
            <view class="form-item">
                <text class="label">手机号</text>
                <text class="phone-text">{{ phone }}</text>
            </view>
        </view>

        <!-- 保存按钮 -->
        <button class="save-btn" @click="saveProfile">保存</button>
    </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'

// 数据模型
const avatar = ref('/static/images/default-avatar.png')
const nickname = ref('Shiny')
const gender = ref<'male' | 'female'>('female') // 默认女
const birthday = ref('2025-08-21')
const phone = ref('133****3333')

// 选择头像
const chooseAvatar = () => {
    uni.chooseImage({
        count: 1,
        sizeType: ['compressed'],
        sourceType: ['album', 'camera'],
        success: res => {
            const tempFilePath = res.tempFilePaths[0]
            avatar.value = tempFilePath
        }
    })
}

// 设置性别
const setGender = (g: 'male' | 'female') => {
    gender.value = g
}

// 显示日期选择器
const showDatePicker = () => {
    uni.showModal({
        title: '选择生日',
        content: '请选择出生日期',
        confirmText: '确定',
        cancelText: '取消',
        success: res => {
            if (res.confirm) {
                uni.navigateTo({
                    url: '/pages/date-picker/date-picker'
                })
            }
        }
    })
}

// 保存资料
const saveProfile = () => {
    uni.showToast({
        title: '保存成功',
        icon: 'success'
    })
}
</script>

<style scoped lang="scss">
.edit-profile-page {
    background-color: #f5f5f5;
    min-height: 100vh;
}

.header {
    display: flex;
    align-items: center;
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
}

.form-container {
    background-color: white;
    margin-top: 20rpx;
    padding: 30rpx;
}

.form-item {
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

    .input-field {
        flex: 1;
        margin-left: 20rpx;
        font-size: 28rpx;
        // border: 1rpx solid #ddd;
        border-radius: 8rpx;
        padding: 10rpx;
        text-align: right;
    }

    .avatar-wrapper {
        display: flex;
        flex-direction: column;
        align-items: center;
        margin-left: 20rpx;

        .avatar {
            width: 80rpx;
            height: 80rpx;
            border-radius: 50%;
            background-color: #e0e0e0;
            margin-bottom: 10rpx;
        }

        .upload-text {
            font-size: 24rpx;
            color: #666;
        }
    }

    .gender-group {
        display: flex;
        gap: 40rpx;
        margin-left: 20rpx;

        .radio-item {
            display: flex;
            align-items: center;
            font-size: 28rpx;
            color: #333;
        }
    }

    .date-picker {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        margin-left: 20rpx;
        flex: 1;

        text {
            font-size: 28rpx;
            color: #333;
        }

        .arrow-icon {
            width: 16rpx;
            height: 16rpx;
        }
    }

    .phone-text {
        font-size: 28rpx;
        color: #666;
        margin-left: 20rpx;
    }
}

.save-btn {
    margin: 40rpx 30rpx;
    background-color: #fcc600;
    color: white;
    border-radius: 10rpx;
    font-size: 32rpx;
}
</style>
