<template>
    <view class="container">
        <!-- 轮播图 -->
        <swiper class="image-gallery" indicator-dots="true" autoplay="true" interval="3000" circular="true">
            <swiper-item v-for="(img, index) in 1" :key="index">
                <image :src="content.image" class="image-item" mode="aspectFill" />
            </swiper-item>
        </swiper>

        <view class="main">
            <!-- 价格与优惠 -->

            <view class="price-section">
                <text class="price-value">¥{{ content.price }}</text>
            </view>

            <!-- 民宿名称与收藏 -->
            <view class="title-section">
                <text class="house-title">{{ content.title }}</text>
                <!--       <text class="collect-btn" @click="toggleCollect">
                    <text class="icon">{{ house.isCollected ? '★' : '⭐' }}</text>
                    {{ house.isCollected ? '已收藏' : '收藏' }}
                </text> -->
            </view>

            <!-- 地址与地图 -->
            <view v-if="latitude && longitude" class="address-section">
                <text class="address">{{ content.address }}</text>
                <map class="map-container" :latitude="latitude" :longitude="longitude" :markers="markers" :scale="16" />
            </view>

            <!-- 时间选择和服务保障 -->
            <view v-if="content.type == 'homestay'" class="select-section">
                <view class="date-section">
                    <view class="date-item">
                        <text class="date-text">{{ checkInDate }}</text>
                        <text class="date-label">入住</text>
                    </view>
                    <view class="date-divider">→</view>
                    <view class="date-item" @click="selectCheckOutDate">
                        <text class="date-text">{{ checkOutDate }}</text>
                        <text class="date-label">离店</text>
                    </view>
                    <view class="calendar-btn" @click="openCalendar">
                        <text>📅 日历</text>
                    </view>
                </view>

                <!-- <uni-calendar ref="calendar" class="uni-calendar--hook" :clear-date="true" :date="info.date" :insert="info.insert" :lunar="info.lunar" :startDate="info.startDate" :endDate="info.endDate" :range="info.range" @confirm="confirm" @close="close" /> -->
                <uni-calendar ref="calendarRef" :insert="false" :start-date="info.startDate" range @confirm="handleConfirm" />
            </view>

            <!-- 图文详情标签页 -->
            <!--      <view class="tabs">
                <view class="tab-item active">图文介绍</view>
            </view> -->

            <view class="tabs">
                <view class="tab-item" :class="{ active: activeTab === 'introduction' }" @click="switchTab('introduction')"> 图文介绍 </view>
                <template v-if="content.type == 'homestay'">
                    <view class="tab-item" :class="{ active: activeTab === 'facility' }" @click="switchTab('facility')"> 设施服务 </view>
                    <view class="tab-item" :class="{ active: activeTab === 'bookingRules' }" @click="switchTab('bookingRules')"> 预订须知 </view>
                </template>
            </view>

            <!-- 描述内容 -->
            <view v-show="activeTab === 'introduction'" class="description">
                <text class="desc-text">{{ content.description }}</text>
                <view v-for="(item, index) in content.listImage" :key="index">
                    <image :src="item" mode="aspectFit" />
                </view>
            </view>

            <!-- 设施服务内容 -->
            <view v-show="activeTab === 'facility'" class="description">
                <view class="facility-list">
                    <view v-for="(item, index) in facilityList" :key="index" class="facility-item">
                        <text class="facility-icon">✅</text>
                        <text class="facility-text">{{ item }}</text>
                    </view>
                </view>
            </view>

            <!-- 预定须知 -->
            <!-- 预定须知 -->
            <view v-show="activeTab === 'bookingRules'" class="description">
                <view class="booking-rules-container">
                    <!-- 入住时间 -->
                    <view class="rule-item">
                        <text class="rule-label">入住时间：</text>
                        <text class="rule-content">14:00以后入住</text>
                        <text class="rule-content">12:00以前退房</text>
                    </view>

                    <!-- 早餐信息 -->
                    <view class="rule-item">
                        <text class="rule-label">早餐信息：</text>
                        <text class="rule-content">无早餐</text>
                    </view>

                    <!-- 住房押金 -->
                    <view class="rule-item">
                        <text class="rule-label">押金：</text>
                        <text class="rule-content">免押金</text>
                    </view>

                    <!-- 实名登记 -->
                    <view class="rule-item">
                        <text class="rule-label">实名登记：</text>
                        <text class="rule-content">请配合完成实名登记，办理入住</text>
                    </view>

                    <!-- 年龄限制 -->
                    <view class="rule-item">
                        <text class="rule-label">年龄限制：</text>
                        <text class="rule-content">平台不允许未成年人独自入住</text>
                    </view>

                    <!-- 接待政策 -->
                    <view class="rule-item">
                        <text class="rule-label">接待政策：</text>
                        <view class="policy-list">
                            <text class="policy-item">不允许商业拍摄</text>
                            <text class="policy-item">不接待非大陆客人</text>
                            <text class="policy-item">不允许吸烟</text>
                            <text class="policy-item">不允许带宠物</text>
                            <text class="policy-item">不允许做饭</text>
                            <text class="policy-item">不允许聚会</text>
                        </view>
                    </view>
                </view>
            </view>
        </view>

        <!-- 预订按钮 -->
        <button class="book-btn" @click="bookRoom">立即预订</button>
    </view>
</template>

<script setup lang="ts">
import { ref, reactive, nextTick } from 'vue'
import { onLoad, onShareAppMessage, onShareTimeline } from '@dcloudio/uni-app'
import dayjs from 'dayjs'

const house = ref({
    isCollected: false // 添加默认值
})
const calendarRef = ref(null)

// 添加在 script setup 部分的合适位置
const activeTab = ref('introduction')

const facilityList = ref(['免费WiFi', '空调', '电视', '热水器', '洗衣机', '厨房', '停车位', '行李寄存'])

const switchTab = tabName => {
    activeTab.value = tabName
}

const info = reactive({
    startDate: dayjs().format('YYYY-MM-DD'),
    lunar: true,
    range: true,
    insert: false,
    selected: []
})

const checkInDate = ref('')
const checkOutDate = ref('')

// 是否显示日期选择器
const showCalendar = ref(false)

// 当前选中的日期（用于计算）
const selectedDates = ref({
    checkIn: new Date(),
    checkOut: new Date(Date.now() + 86400000) // 默认第二天
})

const latitude = ref()
const longitude = ref()
const markers = ref([
    {
        id: 1,
        latitude: '',
        longitude: '',
        title: '民宿位置',
        width: 30,
        height: 30
    }
])

const content = ref({})

const toggleCollect = () => {
    house.value.isCollected = !house.value.isCollected // 修复：正确切换收藏状态
    uni.showToast({
        title: house.value.isCollected ? '已收藏' : '取消收藏', // 修复：移除 this
        icon: 'none'
    })
}

onLoad(options => {
    content.value = JSON.parse(decodeURIComponent(options.content))

    uni.setNavigationBarTitle({
        title: content.value.title
    })

    // 如果内容中有经纬度信息，则使用内容中的数据
    if (content.value.latitude) {
        latitude.value = content.value.latitude
        markers.value[0].latitude = content.value.latitude
    }
    if (content.value.longitude) {
        longitude.value = content.value.longitude
        markers.value[0].longitude = content.value.longitude
    }

    // 更新标记标题
    markers.value[0].title = content.value.title || '民宿位置'
})

const bookRoom = () => {
    if ((checkInDate.value == '' || checkOutDate.value == '') && content.value.type == 'homestay') {
        uni.showToast({
            title: '请选择预订时间',
            icon: 'error'
        })
        return
    }

    uni.showToast({
        title: '预定成功！',
        icon: 'success'
    })

    uni.setStorageSync('goodsInfo', JSON.stringify(content.value))

    uni.navigateTo({
        url: `/pages_theme/order-confirm/index`
    })
}

// 打开日历选择器
const openCalendar = async () => {
    await nextTick()

    console.log(calendarRef)
    calendarRef.value.open()
}

// 选择离店日期
const selectCheckOutDate = () => {
    uni.chooseDate({
        start: formatDate(selectedDates.value.checkIn),
        end: formatDate(new Date(Date.now() + 60 * 24 * 3600000)),
        success: res => {
            const date = new Date(res.date)
            selectedDates.value.checkOut = date
            checkOutDate.value = formatDate(date, true)

            // 更新价格
            updatePrice()
        }
    })
}

// 格式化日期显示（例如：9月3日 今天）
const formatDate = (date: Date, withLabel = false): string => {
    const now = new Date()
    now.setHours(0, 0, 0, 0) // 忽略时间部分
    const tomorrow = new Date(now.getTime() + 86400000)
    tomorrow.setHours(0, 0, 0, 0) // 忽略时间部分

    const checkDate = new Date(date)
    checkDate.setHours(0, 0, 0, 0) // 忽略时间部分

    const year = checkDate.getFullYear()
    const month = checkDate.getMonth() + 1
    const day = checkDate.getDate()

    let label = ''
    if (withLabel) {
        if (checkDate.getTime() === now.getTime()) {
            label = ' 今天'
        } else if (checkDate.getTime() === tomorrow.getTime()) {
            label = ' 明天'
        } else {
            label = ''
        }
    }

    return `${month}月${day}日${label}`
}

// 模拟更新价格（实际应调用接口获取房态）
const updatePrice = () => {
    const diffDays = Math.ceil((selectedDates.value.checkOut.getTime() - selectedDates.value.checkIn.getTime()) / 86400000)
    content.value.price = 135 * diffDays // 示例：每晚135元
}

const handleConfirm = ({ range }) => {
    let { before, after } = range
    checkInDate.value = before
    checkOutDate.value = after || before
}

onShareAppMessage(() => {})

onShareTimeline(() => {})
</script>

<style scoped lang="scss">
.container {
    font-size: 14px;
    background-color: #f8f8f8;
}

.main {
    padding: 0 32rpx;
}

.image-gallery {
    height: 800rpx;
    margin-bottom: 20rpx;
    border-radius: 12rpx;
}

.image-item {
    width: 100%;
    height: 100%;
    border-radius: 12rpx;
}

.price-section {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    margin-bottom: 16rpx;
}

.price-value {
    font-size: 48rpx;
    font-weight: bold;
    color: #ff4f4f;
}

.advantage-btn {
    padding: 8rpx 16rpx;
    font-size: 28rpx;
    color: #333;
    background-color: #ffcc00;
    border: none;
    border-radius: 20rpx;
}

.title-section {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 20rpx;
}

.house-title {
    font-size: 32rpx;
    font-weight: bold;
    color: #333;
}

.collect-btn {
    font-size: 28rpx;
    color: #999;
    cursor: pointer;
}

.icon {
    margin-right: 8rpx;
}

.address-section {
    display: flex;
    flex-direction: column;
    gap: 8rpx;
    padding: 20rpx;
    margin-bottom: 20rpx;
    background-color: white;
    border-radius: 12rpx;
}

.store-name {
    font-weight: bold;
    color: #333;
}

.address {
    font-size: 28rpx;
    color: #666;
}

.map-link {
    margin-top: 8rpx;
    font-size: 28rpx;
    color: #007aff;
    text-align: right;
}

.select-section {
    margin-bottom: 20rpx;
}

.item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20rpx 0;
    border-bottom: 1rpx solid #eee;
}

.label {
    color: #999;
}

.content {
    flex: 1;
    color: #333;
}

.arrow {
    color: #999;
}

.tabs {
    display: flex;
    gap: 40rpx;
    margin-bottom: 20rpx;
}

.tab-item {
    padding: 12rpx 24rpx;
    font-size: 30rpx;
    color: #999;
    border-bottom: 4rpx solid transparent;
}

.tab-item.active {
    color: #ff4f4f;
    border-bottom-color: #ff4f4f;
}

.description {
    padding: 20rpx;
    margin-bottom: 20rpx;
    background-color: white;
    border-radius: 12rpx;
    .facility-list {
        display: flex;
        flex-wrap: wrap;
        gap: 20rpx;
        padding: 20rpx 0;
        border-top: 1rpx solid #eee;
        border-bottom: 1rpx solid #eee;
        .facility-item {
            display: flex;
            align-items: center;
            width: 30%;
            padding: 10rpx 0;
            font-size: 28rpx;
            border-bottom: 1rpx solid #eee;
            .facility-icon {
                margin-right: 10rpx;
                font-size: 24rpx;
                color: #00c853;
            }

            .facility-text {
                flex: 1;
                color: #333;
            }
        }
    }
}

.desc-text {
    line-height: 1.6;
    color: #555;
}

.book-btn {
    width: 100%;
    padding: 24rpx;
    margin-top: 20rpx;
    font-size: 32rpx;
    color: #333;
    background-color: #ffcc00;
    border-radius: 12rpx;
}

.date-section {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20rpx 0;
    margin-bottom: 20rpx;
    font-size: 28rpx;
    background-color: white;
    border-radius: 12rpx;

    .date-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
    }

    .date-text {
        font-weight: bold;
        color: #333;
    }

    .date-label {
        font-size: 24rpx;
        color: #999;
    }

    .date-divider {
        margin: 0 20rpx;
        font-size: 32rpx;
        color: #999;
    }

    .calendar-btn {
        padding: 10rpx 20rpx;
        font-size: 24rpx;
        color: #666;
        cursor: pointer;
        background-color: #f0f0f0;
        border-radius: 20rpx;
    }
}

.tabs {
    display: flex;
    gap: 40rpx;
    padding-bottom: 10rpx;
    margin-bottom: 20rpx;
    border-bottom: 1rpx solid #eee;

    .tab-item {
        padding: 12rpx 24rpx;
        font-size: 30rpx;
        color: #999;
        cursor: pointer;
        border-bottom: 4rpx solid transparent;
    }

    .tab-item.active {
        color: #ff4f4f;
        border-bottom-color: #ff4f4f;
    }
}

.booking-rules-container {
    padding: 20rpx;
    background-color: white;
    border-radius: 12rpx;

    .rule-item {
        padding-bottom: 20rpx;
        margin-bottom: 20rpx;
        border-bottom: 1rpx solid #eee;

        &:last-child {
            padding-bottom: 0;
            margin-bottom: 0;
            border-bottom: none;
        }
    }

    .rule-title {
        display: flex;
        gap: 8rpx;
        align-items: center;
        margin-bottom: 10rpx;
        font-size: 32rpx;
        font-weight: bold;
        color: #333;

        &::before {
            color: #f '4f' f;
            content: '⚠️';
        }
    }

    .rule-label {
        margin-bottom: 8rpx;
        font-size: 28rpx;
        font-weight: bold;
        color: #666;
    }

    .rule-content {
        font-size: 26rpx;
        line-height: 1.6;
        color: #333;
    }

    .policy-list {
        display: flex;
        flex-wrap: wrap;
        gap: 16rpx;
        margin-top: 8rpx;

        .policy-item {
            padding: 6rpx 12rpx;
            font-size: 24rpx;
            color: #666;
            background-color: #f5f5f5;
            border: 1rpx solid #ddd;
            border-radius: 12rpx;
        }
    }
}
</style>
