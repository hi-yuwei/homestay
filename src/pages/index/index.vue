<template>
    <view class="content">
        <!-- 顶部轮播图 -->
        <swiper class="swiper" autoplay interval="3000" circular indicator-dots indicator-color="#ccc" indicator-active-color="#ff6600" indicator-size="12rpx">
            <swiper-item v-for="(item, index) in bannerList" :key="index">
                <image :src="item.url" class="banner-img" mode="aspectFill" />
            </swiper-item>
        </swiper>

        <!-- 导航标签 -->
        <!--         <view class="nav-tabs">
            <view v-for="(tab, index) in navTabs" :key="index" class="nav-tab" @click="handleTabClick(tab)">
                <image :src="tab.icon" class="tab-icon" />
                <text class="tab-text">{{ tab.name }}</text>
            </view>
        </view> -->

        <!-- 主题精选 -->
        <!--         <view class="section">
            <p class="section-title">| 舜耕有家 |</p>
            <view class="theme-list">
                <view v-for="(theme, index) in themeList" :key="index" class="theme-item" @click="goToTheme(theme, index)">
                    <image :src="theme.img" class="theme-img" mode="aspectFill" />
                    <text class="theme-text">{{ theme.title }}</text>
                </view>
            </view>
        </view> -->

        <!-- 精品民宿 -->
        <view class="section">
            <view class="section-title">
                <view class="title-name"> 民宿推荐 </view>
                <view class="title-more" @click="goToMore('/pages/theme/theme')">查看更多</view>
            </view>
            <view class="premium-list">
                <view v-for="(premium, index) in homestayList" :key="index" class="premium-item" @click="goToDetail(premium)">
                    <image :src="premium.image" class="premium-img" mode="aspectFill" />
                    <view class="premium-info">
                        <p class="premium-title">{{ premium.title }}</p>
                        <p class="premium-desc">{{ premium.description }}</p>
                        <!--                   <view class="price-box">
                            <text class="price">¥{{ premium.price }}</text>
                            <image src="/static/images/cart.png" class="cart-icon" />
                        </view> -->
                    </view>
                </view>
            </view>
        </view>

        <!-- 特惠民宿 -->
        <!--         <view class="section">
            <p class="section-title">| 特惠民宿 |</p>
            <view class="discount-list">
                <view v-for="(discount, index) in discountList" :key="index" class="discount-item" @click="goToDetail(discount)">
                    <image :src="discount.img" class="discount-img" mode="aspectFill" />
                    <view class="discount-info">
                        <text class="discount-title">{{ discount.title }}</text>
                        <text class="discount-price">¥{{ discount.price }}</text>
                        <image src="/static/icons/cart.png" class="cart-icon" />
                    </view>
                </view>
            </view>
        </view> -->

        <!-- 民宿攻略 -->
        <view class="section">
            <view class="section-title">
                <view class="title-name"> 游玩攻略 </view>
                <view class="title-more" @click="goToMore('/pages/cart/cart')">查看更多</view>
            </view>
            <view class="guide-list">
                <view v-for="(guide, index) in guideList" :key="index" class="guide-item" @click="goToGuide(guide)">
                    <image :src="guide.img" class="guide-img" mode="widthFix" />
                    <p class="guide-title">{{ guide.title }}</p>
                </view>
            </view>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { onLoad, onShareAppMessage, onShareTimeline } from '@dcloudio/uni-app'
import homestayList from '@/json/homestayJson.js'

// 轮播图数据
const bannerList = ref([{ url: '/static/images/banner2.jpeg' }, { url: '/static/images/banner1.jpeg' }])

// 导航标签
/* const navTabs = ref([
    { icon: '/static/images/special.png', name: '充电式' },
    { icon: '/static/images/guide.png', name: '驿站式' },
    { icon: '/static/images/premium.png', name: '旅居式' },
    { icon: '/static/images/coupon.png', name: '游学式' }
]) */

// 主题精选 - 与 homestay 页面的 menuList 顺序保持一致
const themeList = ref([
    { img: '/static/images/theme1.png', title: '精品民宿' },
    { img: '/static/images/theme4.png', title: '宝藏营地' },
    { img: '/static/images/theme5.png', title: '亲子出行' },
    { img: '/static/images/theme6.png', title: '宠物出游' },
    { img: '/static/images/theme2.png', title: '土特产' },
    { img: '/static/images/theme3.png', title: '闲置物品' }
])

// 特惠民宿
const discountList = ref([
    {
        img: '/static/discount1.jpg',
        title: '温泉酒店度假村',
        price: 480
    },
    {
        img: '/static/discount2.jpg',
        title: '宝藏营地度假',
        price: 520
    },
    {
        img: '/static/discount3.jpg',
        title: '游乐园亲子民宿',
        price: 750
    },
    {
        img: '/static/discount4.jpg',
        title: '宠物出游酒店',
        price: 1250
    }
])

// 民宿攻略
const guideList = ref([
    {
        img: 'https://sns-webpic-qc.xhscdn.com/202509031615/e67ecdfcef10ebdb5753a20428e4f003/notes_pre_post/1040g3k031f4ftaapmm005o4t8550brl740map0o!nd_dft_wlteh_webp_3',
        title: '种菜新手必看！这些工具你都准备好了吗？',
        time: ' 2025-03-18',
        content: `
            <h2>家人们，小菜园大乐趣！</h2>
            <p>今天分享几款种菜必备工具，让耕作更轻松！</p>
            
            <h3>锄头：起垄挖沟，松土小能手！</h3>
            <p>适合翻土、起垄和挖沟，是种植初期的重要工具。</p>
            
            <h3>铁铲：翻土起垄除草，一铲多用！</h3>
            <p>多功能工具，可用于翻土、移栽和清理杂草。</p>
            
            <h3>钉耙：松土除草，平整土地，一耙搞定！</h3>
            <p>特别适合松土和平整土地，工作效率高。</p>
            
            <h3>洒水壶：浇水均匀，方便又高效！</h3>
            <p>控制水量，避免过度浇水，适合精细管理。</p>
            
            <h3>小铲子：移植起苗、轻松实现！</h3>
            <p>小巧灵活，适合移栽幼苗和精细化操作。</p>
            
            <h3>剪刀：植株调整、剪枯叶或老叶、剪摘收获</h3>
            <p>修剪枝叶，保持植物健康生长。</p>
            
            <div class="image-gallery">
                <img src="https://sns-webpic-qc.xhscdn.com/202509031615/e67ecdfcef10ebdb5753a20428e4f003/notes_pre_post/1040g3k031f4ftaapmm005o4t8550brl740map0o!nd_dft_wlteh_webp_3" style="width:100%;"  alt="种菜工具1"/>
                <img src="https://sns-webpic-qc.xhscdn.com/202509031615/8a50ef199b2858d911ff9b209221e8ad/notes_pre_post/1040g3k031f4ftaapmm0g5o4t8550brl7crph5b8!nd_dft_wlteh_webp_3" style="width:100%;"  alt="种菜工具2"/>
            </div>
        `
    },
    {
        img: '/static/images/guide2_0.jpeg',
        title: '🍧台州临海｜三天两夜逛吃穷游攻略❗️',
        time: ' 2025-05-11',
        content: `
            <h2>本地人推荐玩法！</h2>
            <p>溯溪+东湖+江南长城+紫阳老街+府城一日游！圆满了</p>
            
            <div class="section-highlight">
                <h3>1.江南溪望谷溯溪</h3>
                <p><strong>导航：</strong>溪望有茶吃</p>
                <p>本地人玩的小溪谷，旁边就是茶室，我们喝茶的是溪望发发呆茶吧，非常雅致漂亮，小朋友在旁边小溪玩水，大人可以茶室唠嗑</p>
                <p>上午9点没其他人，我们承包了整条小溪，悠哉悠哉，很舒服～</p>
                <p>路边可以停车，10点半左右开始人多</p>
                <p>这边整条小溪都可以溯溪玩，有地方停车停下就可以玩了～</p>
                <p class="tip">小朋友多准备一套衣服，玩水衣服都会湿～亲子真的很👍</p>
            </div>
            
            <div class="section-highlight">
                <h3>2.荣村农家乐</h3>
                <p>本地人去吃的荣记，鱼头是招牌，要提前预约！</p>
                <p>最喜欢的笋尖和庆糕</p>
                <p class="tip">热乎乎刚出炉的庆糕是我这次台州行糯叽叽的巅峰～超级推荐！</p>
            </div>
            
            <div class="section-highlight">
                <h3>3.江南长城</h3>
                <p><strong>推荐路线：</strong>东湖南门-北门-揽胜门-城隍庙-朝天门-紫阳老街</p>
                <p>揽胜门最难爬，但登上后风景最美</p>
                <p>城墙最经典的景色就是北固山到望江门这段S城墙，还可以俯瞰东湖和城区风光！</p>
                <p>总共不到200个台阶，小朋友跑着上去的，老人稍微喘一点，但完全可以接受</p>
                <p class="tip">先苦后甜，真心值得！亲子旅游的可以尝试！没那么可怕！</p>
                <p>今天下午大雨，我们雨停后才出门</p>
                <p>到时4点半了，放弃了东湖</p>
                <p>原计划估计要3个多小时</p>
                <p>游东湖半小时，大家预留好时间</p>
                <p>城门18点会关闭，如果和我们一样去得晚，可以揽胜门进，梅园出来</p>
                <p>走一段就到了紫阳老街的悟真坊</p>
                <p>北边游客少，老街很好拍</p>
                <p class="tip">真心推荐亲子旅行的朋友傍晚去爬长城，人少景美又不晒，能拍到落日余晖，我们很舒服地逛了2个多小时</p>
            </div>
            
            <div class="section-highlight">
                <h3>4.紫阳老街</h3>
                <p>悟真坊这边人真的少</p>
                <p><strong>推荐！</strong>芝士拉丝金币20，原味金币12</p>
                <p>口感像大型的鸡蛋仔，里面放了厚厚的芝士可以拉丝</p>
                <p>网红的其他小吃都吃了，没啥特别感觉</p>
                <p>反倒是三楼饭店的142元的双人团餐超出预期</p>
                <p>家常菜都不错，三大两小还没吃完！菜量良心</p>
            </div>
            
            <div class="section-highlight">
                <h3>5.府城，晚上免费，夜景真心不错</h3>
            </div>
            
            <div class="section-highlight">
                <h3>6.回来步行经过一条居民老街</h3>
                <p><strong>导航：</strong>洪池路</p>
                <p>全是各种街边小店，都是附近居民吃的，不好吃的开不下去的！我买了黑米糕，火龙果糕10元一斤，千层糕和枣糕8元一斤，糯叽叽的Q弹Q弹的，一小块顶饱，比网红的那些好吃多啦！有空的朋友可以去逛逛！便宜又好吃！</p>
            </div>
            
            <div class="image-gallery">
                <img src="/static/images/guide2_0.jpeg" style="width:100%;" alt="临海风景1"/>
                <img src="/static/images/guide2_1.jpeg" style="width:100%;" alt="临海风景2"/>
                <img src="/static/images/guide2_2.jpeg" style="width:100%;" alt="临海风景3"/>
                <img src="/static/images/guide2_3.jpeg" style="width:100%;" alt="临海风景4"/>
            </div>
        `
    },
    {
        img: '/static/images/guide3_0.jpeg',
        title: '游临海，走遍天下为家🌊',
        time: ' 2025-05-11',
        content: `
            <h2>台州临海·亲子一日游｜感受浙江宝藏古城</h2>
            
            <div class="info-box">
                <p><strong>📍地点：</strong>紫阳街+府城墙+临海市博物馆</p>
                <p><strong>🚗交通：</strong>自驾（🅿️停车方便）</p>
                <p><strong>🎫门票：</strong>府城墙💰60（18周岁以下免费🆓）</p>
                <p><strong>🗺游玩路线：</strong></p>
            </div>
            
            <div class="section-highlight">
                <h3>🟠第一站：紫阳街（🕐2小时）</h3>
                <p><strong>📍紫阳街小吃推荐：</strong></p>
                <ul>
                    <li>胡记蛋清羊尾（紫阳街53号）</li>
                    <li>陈记乌米麻糍（紫阳街87号）</li>
                    <li>王天顺海苔饼（紫阳街335号）</li>
                    <li>王阿姨梅花糕（紫阳街216号）</li>
                    <li>府城吕氏泡虾（紫阳街141号）</li>
                    <li>荣家小吃（紫阳街76号）</li>
                    <li>临食记（紫阳街22号）</li>
                    <li>白糊糊杂铺（紫阳街19号）</li>
                    <li>标准之外（紫阳街219号）九九海苔饼（紫阳街99号）</li>
                </ul>
                <p>📍一路走到兴善门就到了龙兴寺，可以小逛一下买一杯见佛咖啡</p>
            </div>
            
            <div class="section-highlight">
                <h3>🟠第二站：府城墙（🕐2小时）</h3>
                <p><strong>🎫门票：</strong>60/人，18周岁以下免费🆓</p>
                <p><strong>🚌交通：</strong>兴善门出后乘坐公交2号线到北固山，乘黄小巴到揽胜门🆓</p>
                <p><strong>🗺路线：</strong>（揽胜门进-朝天门出）从揽胜门到白云楼是一段上坡路，后面总体就是下坡，小朋友也能全程走下来，一路上风景很赞，走走停停正好花费2⃣️小时</p>
            </div>
            
            <div class="section-highlight">
                <h3>🟠第三站：临海市博物馆（🕐1小时）</h3>
                <p><strong>🎫门票：</strong>当天GZH预约即可🆓</p>
                <p><strong>⏰展项：</strong></p>
                <ul>
                    <li>2⃣️楼：历史陈列馆</li>
                    <li>3⃣️楼：翼龙厅</li>
                    <li>4⃣️楼：民俗厅</li>
                </ul>
            </div>
            
            <div class="section-highlight">
                <h3>📍一日游路线 #一日游</h3>
                <ol>
                    <li>【1】灵湖：台州"小洱海"，免门票，公园20分钟效应是真的，环湖骑行真的很惬意～</li>
                    <li>【2】临海博物馆：就在灵湖对面，设有翼龙厅，适合带小朋友去，记得带身份证，周一闭馆～</li>
                    <li>【3】紫阳古街：千年台州城府的缩影，糯叽叽美食小天堂，街上还有朱自清纪念馆、中国人民银行旧址等景点。</li>
                    <li>【4】东湖：台州"小西湖"，放大版苏州园林，门票15元，亭台楼阁俱全，湖光山色。</li>
                    <li>【5】台州府城城墙：在东湖对面，有"江南八达岭"之称，明代戚继光抗倭时所造，门票55元，全程6公里。</li>
                    <li>【6】夜游紫阳街：紫阳街值得白天夜晚各来一次，体验完全不一样。灯火宋城，夜市十分热闹～</li>
                </ol>
            </div>
            
            <div class="section-highlight">
                <h3>🏠关于住宿： #临海住宿</h3>
                <p>可以住紫阳街附近，吃逛都有，去哪儿都方便～</p>
            </div>
            
            <div class="section-highlight">
                <h3>🍡关于美食： #临海美食</h3>
                <p>海苔饼、泡虾、蛋清羊尾、乌饭麻糍、嵌糕、梅花糕、扁食</p>
            </div>
            
            <div class="image-gallery">
                <img src="/static/images/guide3_0.jpeg" style="width:100%;" alt="临海风景1"/>
                <img src="/static/images/guide3_1.jpeg" style="width:100%;" alt="临海风景2"/>
                <img src="/static/images/guide3_2.jpeg" style="width:100%;" alt="临海风景3"/>
                <img src="/static/images/guide3_3.jpeg" style="width:100%;" alt="临海风景4"/>
            </div>
        `
    },
    {
        img: '/static/images/guide4_0.jpeg',
        title: '溜娃去临海！2天1夜亲子游攻略亲测好用',
        time: ' 2025-05-11',
        content: `
            <h2>杭州-临海（紫阳街丨江南长城丨东湖）</h2>
            <p>杭州出发台州临海2天1夜亲子游攻略来啦！节奏轻松，吃喝玩乐全涵盖，适合周末游，说走就走，快带娃冲！</p>
            
            <div class="section-highlight">
                <h3>🚗出行准备</h3>
                <ul>
                    <li><strong>👟装备：</strong>外穿拖鞋（夏季雨季需要）运动鞋，爬江南长城会用到。</li>
                    <li><strong>🍼补给：</strong>便携水壶、小零食，孩子随时可能饿。</li>
                    <li><strong>👕穿搭：</strong>轻便透气的衣物，再带一件防晒薄外套，早晚温差用得上，江南长城适合长裤防蚊虫。</li>
                    <li><strong>🎒其他：</strong>防晒霜、太阳帽、墨镜、便携扇、驱蚊喷雾、止痒膏、充电宝，拍照和防嗮都不能少。</li>
                </ul>
            </div>
            
            <div class="section-highlight">
                <h3>🗺游玩路线</h3>
                
                <h4>Day1：</h4>
                <ul>
                    <li><strong>上午：</strong>从杭州坐高铁🚄1.5小时左右到临海站，打车直奔酒店办理入住，放行李稍作休息。</li>
                    <li><strong>中午：</strong>去当地饭店品尝当地特色美食，炒麻糍、姜汁调蛋、麦饼和特色小海鲜，娃都超爱</li>
                    <li><strong>下午：</strong>慢悠悠晃进紫阳街，带娃穿梭在古街，看青石板路（越往北商业味道越淡人也少下来，全长一公里左右，逛下来一个小时出头很够了），还能在街边特色小店淘小玩意儿。一路炫美食，刚出炉的海苔饼酥脆掉渣（但是一个吃完挺腻了），乌饭麻糍软糯香甜（是糯叽叽人喜欢哒），青草糊草本味道很清爽，就像我们温州的黑凉粉，哈哈哈每一口都是童年味道。</li>
                    <li><strong>晚上：</strong>继续在紫阳街感受夜市氛围和夜景（和白天不一样），预计6点左右开始游街表演，这几天处于雨季，我们错过了。晚上6点之后从兴善门可以免门票上江南长城（台州府城墙）</li>
                </ul>
                
                <h4>Day2：</h4>
                <ul>
                    <li><strong>早上：</strong>在酒店享用早餐后，前往江南长城，开启"小长城"早锻炼，全程约6公里全部爬完预计3小时，沿途风景非常不错，还能给孩子讲讲戚继光抗倭历史。爬累了就休息，每隔一段距离就有休息点。我们从揽胜门上，城隍庙下，属于先苦后甜路线🤣揽胜门先走完198台阶（比较抖），然后一路从八号敌台到五号敌台打卡，大概走了三分之一，预计1到1.5小时，从城隍庙下来了（门票费60需要带身份证，未成年人免费不用身份证直接进，7点前和18点之后免门票）</li>
                    <li><strong>中午：</strong>从城隍庙出来后，打车去当地人推荐的府上人家吃午饭，本地餐馆也不错，比较清爽又美味。</li>
                    <li><strong>下午：</strong>到东湖公园（晚于4点半不让进），租一艘小船🚣‍♀️ （90元4人头一船，30分钟，超时3元/分钟）下雨天还是非常不错的，准备点喂鱼食物，小朋友超爱</li>
                </ul>
                
                <p>之后返程</p>
                <p class="tip">这趟临海亲子游，主打轻松和文化熏陶，没有太多预期就感觉还不错。</p>
            </div>
            
            <div class="image-gallery">
                <img src="/static/images/guide4_0.jpeg" style="width:100%;" alt="临海亲子游1"/>
                <img src="/static/images/guide4_1.jpeg" style="width:100%;" alt="临海亲子游2"/>
                <img src="/static/images/guide4_2.jpeg" style="width:100%;" alt="临海亲子游3"/>
                <img src="/static/images/guide4_3.jpeg" style="width:100%;" alt="临海亲子游4"/>
            </div>
        `
    }
])

// 方法
const handleTabClick = (tab: any) => {
    console.log('点击了：', tab.name)
}

const goToTheme = (theme: any, index: number) => {
    // 使用本地存储传递参数
    uni.setStorageSync('activeTab', index)
    uni.switchTab({
        url: '/pages/theme/theme'
    })
}

const goToDetail = (item: any) => {
    let content = JSON.stringify(item)
    uni.navigateTo({
        url: '/pages_theme/homestay-details/index' + '?content=' + content
    })
}

const goToMore = (path: string) => {
    uni.switchTab({
        url: path
    })
}

const goToGuide = (guide: any) => {
    console.log('跳转到攻略：', guide.title)
    uni.navigateTo({
        url: `/pages_theme/article/index?articleData=${encodeURIComponent(JSON.stringify(guide))}`
    })
}

onShareTimeline({})

onShareAppMessage({})
</script>

<!-- <style>
.article-content {
    font-size: 28rpx;
    line-height: 42rpx;
    color: #333;
    padding: 20rpx;
    background-color: white;
    border-radius: 12rpx;
    box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
    margin: 20rpx;

    h2 {
        font-size: 32rpx;
        font-weight: bold;
        color: #ff6600;
        margin: 20rpx 0;
        text-align: center;
        border-bottom: 2rpx solid #ff6600;
        padding-bottom: 10rpx;
    }

    h3 {
        font-size: 30rpx;
        font-weight: bold;
        color: #ff6600;
        margin: 18rpx 0 10rpx 0;
    }

    h4 {
        font-size: 28rpx;
        font-weight: bold;
        color: #666;
        margin: 16rpx 0 8rpx 0;
    }

    p {
        margin: 12rpx 0;
        word-wrap: break-word;

        &.tip {
            background-color: #fff8e1;
            border-left: 6rpx solid #ffc107;
            padding: 12rpx 16rpx;
            margin: 16rpx 0;
            border-radius: 0 8rpx 8rpx 0;
            color: #5d4037;
        }

        &:first-child {
            margin-top: 0;
        }
    }

    .info-box {
        background-color: #e3f2fd;
        border-left: 6rpx solid #2196f3;
        padding: 16rpx;
        margin: 16rpx 0;
        border-radius: 0 8rpx 8rpx 0;

        p {
            margin: 8rpx 0;
        }
    }

    .section-highlight {
        background-color: #fafafa;
        border-radius: 8rpx;
        padding: 16rpx;
        margin: 16rpx 0;
        border: 1rpx solid #eee;

        &:hover {
            box-shadow: 0 2rpx 6rpx rgba(0, 0, 0, 0.05);
        }
    }

    ul,
    ol {
        margin: 16rpx 0;
        padding-left: 40rpx;

        li {
            margin: 8rpx 0;
            position: relative;
        }
    }

    ul li {
        &::before {
            content: '•';
            color: #ff6600;
            font-weight: bold;
            position: absolute;
            left: -20rpx;
        }
    }

    ol li {
        &::before {
            content: counter(list-item) '.';
            color: #ff6600;
            font-weight: bold;
            position: absolute;
            left: -25rpx;
        }
    }

    img {
        width: 100%;
        height: auto;
        margin: 16rpx 0;
        border-radius: 8rpx;
        display: block;
        box-shadow: 0 2rpx 6rpx rgba(0, 0, 0, 0.1);
    }

    .image-gallery {
        display: flex;
        flex-direction: column;
        gap: 16rpx;
        margin: 20rpx 0;
    }

    strong {
        color: #ff6600;
        font-weight: bold;
    }
}
</style> -->

<style scoped lang="scss">
$primary-color: #ff6600;
$bg-color: #f5f5f5;
$text-color: #333;

.content {
    flex: 1;
    padding-bottom: 20rpx;
    background-color: $bg-color;

    .swiper {
        width: 100%;
        height: 800rpx;
    }

    .banner-img {
        width: 100%;
        height: 100%;
    }

    .nav-tabs {
        display: flex;
        justify-content: space-around;
        padding: 20rpx 0;
        background-color: white;
        border-bottom: 1rpx solid #eee;

        .nav-tab {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20rpx;
            text-align: center;

            .tab-icon {
                width: 60rpx;
                height: 60rpx;
            }

            .tab-text {
                font-size: 28rpx;
                color: $text-color;
            }
        }
    }

    .section {
        margin: 30rpx 20rpx;
        background-color: #fff;
        border-radius: 26rpx;
        box-shadow: 0 0 10rpx rgba(0, 0, 0, 0.1);

        .section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;

            padding: 40rpx 20rpx;
            font-size: 32rpx;
            color: $text-color;
            text-align: center;
            border-radius: 26rpx;

            .title-name {
                font-size: 30rpx;
                font-weight: 700;
            }
            .title-more {
                padding: 10rpx;
                font-size: 24rpx;
                background-color: #eee;
                border-radius: 10rpx;
            }
        }
    }

    .theme-list,
    .discount-list {
        display: flex;
        flex-wrap: wrap;
        gap: 20rpx;
    }

    .guide-list {
        display: flex;
        flex-wrap: wrap;
        gap: 20rpx;
        justify-content: space-between;
        padding: 10px;
        .guide-item {
            width: 48%;
            .guide-title {
                padding: 4px;
                font-size: 12px;
            }
        }
    }

    .premium-list {
        .premium-item {
            padding: 0 10px;
            .premium-img {
                width: 100%;
                height: 330rpx;
            }
        }
    }

    .theme-list {
        justify-content: center;
    }

    .theme-item,
    .discount-item,
    .guide-item {
        position: relative;
        width: 30%;
        overflow: hidden;
        border-radius: 12rpx;
        box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
    }

    .theme-img,
    .discount-img,
    .guide-img {
        width: 100%;
        height: 200rpx;
    }

    .theme-text {
        position: absolute;
        bottom: 0;
        left: 0;
        width: 100%;
        padding: 10rpx;
        font-size: 28rpx;
        color: #fff;
        text-align: center;
    }

    .premium-info,
    .discount-info {
        padding: 10rpx;
    }

    .premium-title {
        font-size: 30rpx;
        color: $text-color;
    }

    .premium-desc {
        display: -webkit-box;
        margin: 10rpx 0;
        overflow: hidden;
        font-size: 24rpx;
        color: #666;
        text-overflow: ellipsis;
        -webkit-line-clamp: 2; /* 设置为2表示显示2行 */
        -webkit-box-orient: vertical;
    }

    .price-box {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-top: 10rpx;
        text-align: right;

        .price {
            font-size: 32rpx;
            font-weight: bold;
            color: $primary-color;
        }

        .cart-icon {
            width: 40rpx;
            height: 40rpx;
        }
    }

    .discount-title {
        font-size: 28rpx;
        color: $text-color;
    }

    .discount-price {
        margin-top: 10rpx;
        font-size: 28rpx;
        font-weight: bold;
        color: $primary-color;
    }
}
</style>
