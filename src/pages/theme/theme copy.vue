<template>
    <view>
        <view class="custom-nav" :style="{ paddingTop: statusBarHeight + 'px', height: navHeight + 'px' }">
            <view class="nav-content">
                <text class="nav-title"></text>
            </view>
        </view>
        <view class="content">
            <!-- 左侧分类列表 -->
            <view class="left-menu">
                <view v-for="(item, index) in menuList" :key="index" class="menu-item" :class="{ active: currentIndex === index }" @click="handleMenuClick(index)">
                    {{ item.name }}
                </view>
            </view>

            <!-- 右侧内容区域 -->
            <view class="right-content">
                <scroll-view scroll-y :style="{ height: 'calc(100vh - ' + (statusBarHeight + navHeight) + 'px - 120rpx)' }" @scrolltolower="onScrollToLower">
                    <view v-for="(item, index) in contentList[currentIndex]" :key="index" class="content-item" @click="goToDetail(item)">
                        <image :src="item.image" class="item-image" />
                        <div class="content-main">
                            <view class="item-header">
                                <text>{{ item.title }}</text>
                            </view>

                            <view class="cart-icon">
                                <text class="price">¥{{ item.price }}</text>
                                <image src="/static/images/cart.png" class="cart-img" />
                            </view>
                        </div>
                    </view>
                </scroll-view>
            </view>
        </view>
    </view>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { onLoad, onShow, onHide, onUnload } from '@dcloudio/uni-app'
import homestayList from '@/json/homestayJson.js'

// 状态栏高度和导航栏高度
const statusBarHeight = ref(0)
const navHeight = ref(44) // 默认导航栏高度

// 定义菜单列表
const menuList = [{ name: '精品民宿' }, { name: '宝藏营地' }, { name: '亲子出行' }, { name: '宠物出游' }, { name: '土特产' }, { name: '闲置物品' }]

// 定义内容列表
const contentList = [
    homestayList,
    [
        {
            title: '星空露营基地',
            price: 480,
            image: 'https://p2.itc.cn/q_70/images03/20220701/390f40d5a06e4ae2a53907314c917b5a.jpeg',
            address: '',
            quantity: 1,
            selected: true,
            description: `——1️⃣自带食物
💰58/人
提供天幕、桌椅、卡式炉、烤炉、碳、大锅、等各项设施
——2️⃣128/人
1、应季水果1份
2、茶水饮料无限畅饮（可乐、雪碧、芬达、矿泉水）
3、烧烤无限自助（五花肉、牛肉串、鸡翅中、腊肠小串、羊肉串、骨肉相连、玉米粒串、大热肉肠、鱿鱼、鸡胗、鱼豆腐、翅尖、金针菇、小馒头、娃娃菜、香菇、年糕、素果等）
4、更多露营小游戏（麻将、飞行棋、大富翁、扑克牌、狼人杀等）
还有K歌、露天电影、篝火晚会等你体验哦
儿童1.5以下半价 三周岁以内免费`
        },
        {
            title: '湖边野营小屋',
            price: 620,
            image: 'https://p2.itc.cn/q_70/images03/20220506/54410151704047b6b89734f1e35e2621.jpeg',
            address: '',
            quantity: 1,
            selected: true,
            description: `在台州临海，挖到一个神仙级免费玩水地！清澈见底的溪流、超有feel的溪谷巨石、满眼绿意🌿，人少景美还免费！夏天玩水溯溪、露营野餐绝了！
📍位置：浙江省台州市临海市汛桥镇光明村
（导航搜“野山浪客光明溪谷营地”，溪谷就在旁
1.  玻璃水溪流💧 水质真的巨清！水流平缓，踩水、捞小鱼、打水仗都超适合！冰冰凉凉消暑满分！
2.  拍照圣地！📸溪谷里的大石头、浅滩、树荫光影… 随手一拍都是森系大片！氛围感拉满，真的会被美哭！
3.  小众清静！(宝藏预警！) 比起人挤人的网红地，这里真的人少很多！强烈建议工作日或周末下午3点后去体验感飙升！承包整片溪谷不是梦！
4.  免费玩水+露营！🏕️ 溪边这片区域是免费的！可以搭帐篷、天幕野餐。也适合溯溪新手来体验探险乐趣！旁边有“光明溪谷营地”（收费），环境也不错，看个人选择啦~
5.  🆘血泪教训：防蚊虫！野外蚊虫真的多！驱蚊水、防蚊贴请务必带足！别让它们坏了兴致！
野山浪客每个月都会举办特别活动！组营地露营一晚只要100💰提供水电！真心觉得是个宝藏地！分享给想找清凉、爱拍照、喜欢自然的你们！冲鸭！`
        }
    ],
    // 亲子活动 (索引4)
    [
        {
            title: '儿童游乐民宿',
            image: 'https://dimg04.c-ctrip.com/images/1mc6312000i0o92zt63EF_R_600_400_R5_D.jpg',
            price: 1000,
            address: '下各镇羊棚头村南1号仙居',
            quantity: 1,
            selected: true,
            description: `抓着假期的尾巴再去一趟莫干山⛰️
然后我好像又挖到宝藏民宿了👍🏻
房间里居然有滑滑梯➕海洋球池
哪个小朋友看了不迷糊
直接硬控小孩们一下午
	
傍晚凉快点的时候和姐姐一块去泳池玩了会水
泳池正好被房子挡住，一点都不会晒到
民宿下面就有可以溯溪的地方
浅浅的，小朋友可以捞鱼🐟玩水什么的
傍晚吹着风，好舒服～
第二天的早饭量也足，两大两小都吃不完😂
	
这才是带娃度假的正确打开方式✨`
        },
        {
            title: '亲子农场体验',
            price: 750,
            image: 'https://img0.baidu.com/it/u=3463151018,563774584&fm=253&fmt=auto&app=138&f=JPEG?w=750&h=500',
            address: '下各镇羊棚头村南1号仙居',
            quantity: 1,
            selected: true,
            description: `静谧地栖息于浙东括苍山的巍峨脚下——羊棚头村，被2000余亩绚烂的樱桃与桃花海洋温柔环抱。四季轮回，草莓的鲜甜、樱桃的娇艳、枇杷的甘润、桑葚的馥郁、杨梅的炽烈、葡萄的晶莹及猕猴桃的清新，轮番上演，邀您共赴一场场味蕾的盛宴。晨曦初照，开门即见福星山巍峨耸立；仰望苍穹，括苍洞（中国道教第十洞天）云雾缭绕，道家智慧若隐若现；转身之间，括苍水库（大牛山）碧波荡漾，背靠仙居八景之一的麻姑岩，历史与自然交织的画卷缓缓展开。千年古樟树静静守候，情侣们在此许下永恒誓言；明清古祠堂两座毗邻而立，岁月静好；左侧荷花池中，锦鲤悠然游弋，古民居五座沿水街错落有致，四季更迭，鸟语花香，美不胜收。民宿之内，高档白蜡木家具与精致装修相得益彰，环保涂料与硅藻泥墙体散发自然气息，中央空调与智能供水系统让居住更加舒适便捷，房间配置直追星级酒店标准。一层宽敞公共区域，餐厅、茶室、卡吧、咖吧一应俱全，满足您的多元需求；二楼定制会议厅与棋牌室，为商务与休闲提供完美空间。室外1200平方米开阔场地，无论是团队建设还是亲友聚会，都能轻松容纳。 民宿餐饮，源自村民自给自足的田园生活，菜肴新鲜健康，自助早餐精选时令粗粮，经由厨师匠心烹饪，美味与营养并重。午后时光，鲜花下午茶甜蜜诱人，280米蔷薇花墙绚烂夺目，朋友圈因你而美；入门茅草屋顶，古朴亲切，仿佛穿越时光；超大泳池碧波荡漾，洗去一身疲惫，重获宁静与活力。满园鲜花与果树交相辉映，贴心管家服务无微不至，让人恍若步入诗画之中，花间一壶茶，此生半日闲。`
        }
    ],
    // 宠物出游 (索引5)
    [
        {
            title: '宠物友好民宿',
            price: 890,
            image: '/static/images/homestay1.jpg',
            address: '',
            quantity: 1,
            selected: true,
            description: `成功解锁小野杭州
秋天的第一场户外活动‼️
	
#蔚来之夏｜萌宠好搭子派对# 圆满收官~🎉
.
	
🖼️狗狗最爱户外
草地撒欢 小溪打滚
沾染上自然的味道🌿
那是狗狗的快乐来源
.
🐕趣味互动小游戏
阳光不燥 微风正好
看准栏杆 一二三“跳”！
放肆玩乐，尽情撒野
今天的小狗也活力满分💯
.
🏕️宠物品牌小市集
训犬师答疑解惑
老中医现场看诊👨🏻‍⚕️
每一次交流
都能让爸爸妈妈更了解“我”！🐶
·
感谢到场的每一位伙伴和每一只毛孩子，我们希望收集更多大家的笑脸，珍藏每一份快乐！`
        },
        {
            title: '宠物主题度假屋',
            price: 1180,
            image: '/static/images/homestay2.jpg',
            address: '',
            quantity: 1,
            selected: true,
            description: `🐾名字自带宠物体质！桐乡狗GO乐园，白天承包整片快乐星球🌍
📍坐标：临海
💰费用：免费🆓
⏰最佳时段：工作日14:00-17:30（人少到仿佛包场！）
✨解锁隐藏玩法：
1️⃣ 人宠双自由
白天几乎看不到其他游客，狗狗可以撒欢奔跑（确保没人可松绳），主人坐在湖边发呆、看书、喝咖啡☕️，真正实现“人宠互不打扰”的治愈时光。
2️⃣ 设施细节控
• 专属清洁站：园区配备狗狗清洁箱（不过我去的时候好像已经空了），还有干净的给主人的公共厕所。
• 分区管理：人宠互动区、狗狗运动区、休闲漫步区明确划分，社恐狗狗也能找到舒适区。
• 打卡点：各种专门为狗狗设计的打卡牌子，以及可以跳圈和绕柱。
3️⃣ 文明养宠
• 牵好牵引绳
• 及时清理便便（垃圾桶分布密集）`
        }
    ],
    [
        {
            title: '涌泉蜜桔',
            image: '/static/images/yymj.jpeg',
            price: 20,
            address: '',
            quantity: 1,
            selected: true,
            description: `“能连皮吃的神仙蜜桔！”台州1800年贡品爆汁实测｜甜到犯规！
“天下一奇，吃橘带皮！”这句江湖传说说的就是它——临海涌泉蜜桔！作为三国时期就开始种植的“活化石桔子”，今年我终于吃到正宗核心产区的 高山老树果，一口颠覆对桔子的认知！
绝绝子暴击点
1. 甜度18°+，直接榨糖不用加水！
普通桔子甜度≈12°，涌泉高山蜜桔昼夜温差+砂质土壤加持，糖分直飙18°！像在咬橘子味冰糖，爆汁到呛喉咙！
2. “果冻肉感”带皮吃！
皮薄到透光（仅1mm！），剥开瞬间汁水炸手！果肉嫩到没牙老人都能吸着吃，连桔络都化渣，真正的“吃橘不狼狈”。
3. 30年老树·有机种植
核心产区升平果园的老树龄=甜度密码！坚持人工除草、山泉灌溉，孕妇宝宝放心啃~`
        },
        {
            title: '临海杨梅',
            image: '/static/images/yangmei.jpeg',
            price: 26,
            address: '',
            quantity: 1,
            selected: true,
            description: `临海是浙江省最大的杨梅生产基地县之一，栽培杨梅面积达11万亩，年产量4万吨，产值近2亿元，是临海市水果业中仅次于柑橘的第二大产业。
临海早大梅是临海本地水梅的变异良种，早熟、果形大、耐贮藏、品质优。临海东魁杨梅果形特大、色泽艳丽、酸甜适口、风味浓郁。2003年临海市白水洋上游杨梅产业合作社生产的“上游”牌东魁杨梅获“浙江省十大精品杨梅”，2005年被评为省级农业名牌产品。临海杨梅种植面积超万亩的镇有3个，白水洋镇还被授予“浙江杨梅之乡”称号`
        },
        {
            title: '羊岩勾青',
            image: '/static/images/yygq.jpeg',
            price: 30,
            address: '',
            quantity: 1,
            selected: true,
            description: `羊岩勾青
产地：浙江省临海市河头镇羊岩山。
羊岩勾青产自浙江省台州市临海市河头镇羊岩山，色泽青绿，蜷曲勾回，故名。羊岩勾青属于新创制名茶，创制于1989年。羊岩茶场海拔750米，生态良好，羊岩勾青也是比较少见的半环形茶。
茶的特征
〔外形〕蜷曲勾回
〔色泽〕翠绿鹅黄，带有银毫
〔汤色〕清绿明亮
〔香气〕香高持久
〔滋味〕甘醇爽口
〔叶底〕细嫩成朵

识 羊岩勾青色泽翠绿或黄绿，油润有光泽，外形蜷曲，白毫显露，完整紧实。

泡 宜使用直筒玻璃杯或薄胎盖碗冲泡，水温75~80℃，置茶量约为主泡器的1/4，下投法和中投法均可，第一泡冲泡半分钟，可泡4泡，每泡增加浸泡时间10秒。

品 冲泡后，香气清高，呈现花香之感，茶汤入口会有轻微的苦涩感，但回味浓醇、甘鲜，口舌生津。`
        }
    ],
    [
        {
            title: '农田',
            image: 'https://pic0.sucaisucai.com/13/39/13939450_2.jpg',
            price: 360,
            address: '',
            quantity: 1,
            selected: true,
            description:
                '我们有一片空闲的农田，位置优越，交通便利，租期一天，非常适合种植各种农作物或用于农业项目。目前这片农田暂时空闲，诚邀有兴趣的农户或企业前来租用，提供优质的土壤和丰富的水源。租期灵活，可根据需求协商。无论是想进行农作物种植、养殖，还是其他农业相关项目，都欢迎联系我们，期待为您提供一片富饶的土地，助力您的农业事业'
        },
        {
            title: '竹林',
            price: 280,
            image: 'https://q9.itc.cn/q_70/images03/20250627/f558617db04c490bb567e029744f9b2a.jpeg',
            address: '',
            quantity: 1,
            selected: true,
            description: `竹，是东方的君子。它中空外直，节节向上，不蔓不枝，宁折不弯。立于山野之间，自成风骨；摇曳清风之中，飒飒有声。

入竹林者，先闻其声。风穿林打叶，簌簌如私语，又似远似近的潮声。竹叶相摩，千百年来总是如此作响，不问人间兴衰。阳光筛过密叶，碎金似的洒在苔痕斑驳的地上，明明灭灭，恍若流年。

竹根在地下默默相连，纵横交错，一如人世间那些看不见的缘分。新笋在春雨后破土，带着一股倔强的生机；老竹则伫立经年，风雨在其身上刻下痕迹，却未曾改变它挺拔的姿态。

文人墨客常以竹自况，爱其虚怀若谷。东坡先生甚至说：“宁可食无肉，不可居无竹。”竹之清影，能洗心尘；竹之清响，能涤俗虑。在竹林中行走的人，脚步不自觉便慢了，呼吸也不自觉便深了。

竹虽柔韧，却有着惊人的生命力。雪压枝头时低垂，雪化后依然挺立如初。这种柔中带刚的品格，或许正是东方智慧的精髓——外圆内方，和而不同。

夜幕降临，竹影婆娑，与月光共舞。此时若有一笛声自林间升起，清越孤高，怕是连山鬼也要驻足聆听。

竹依旧年年发新枝，不问谁曾来过，又将去向何方。它只是静立在那里，成为时间本身。`
        },
        {
            title: '小院',
            price: 720,
            image: 'https://pic.rmb.bdstatic.com/bjh/250403/dump/c5ba2e2eccf976158e5ba54adfb12d66.jpeg',
            address: '',
            quantity: 1,
            selected: true,
            description:
                '我们有一片空闲的农田，位置优越，交通便利，租期一天，非常适合种植各种农作物或用于农业项目。目前这片农田暂时空闲，诚邀有兴趣的农户或企业前来租用，提供优质的土壤和丰富的水源。租期灵活，可根据需求协商。无论是想进行农作物种植、养殖，还是其他农业相关项目，都欢迎联系我们，期待为您提供一片富饶的土地，助力您的农业事业'
        }
    ]
]

// 当前选中的菜单索引
const currentIndex = ref(0)

// 处理菜单点击事件
const handleMenuClick = (index: number) => {
    uni.setStorageSync('activeTab', index)
    currentIndex.value = index
}

// 滚动到底部时自动切换栏目
const onScrollToLower = () => {
    // 获取当前索引
    const current = currentIndex.value

    // 如果不是最后一个菜单项，则切换到下一个
    if (current < menuList.length - 1) {
        currentIndex.value = current + 1
    } else {
        // 如果已经是最后一个，可以循环回到第一个，或保持不变
        // 这里选择回到第一个
        currentIndex.value = 0
    }
}

const goToDetail = (item: any) => {
    let content = encodeURIComponent(JSON.stringify(item))
    uni.navigateTo({
        url: '/pages_theme/homestay-details/index' + '?content=' + content
    })
}

onShow(() => {
    // 从本地存储获取activeTab参数
    const storedTabIndex = uni.getStorageSync('activeTab')
    if (storedTabIndex !== '' && storedTabIndex !== undefined && storedTabIndex !== null && storedTabIndex >= 0 && storedTabIndex < menuList.length) {
        currentIndex.value = storedTabIndex
        // 清除存储的值，避免下次进入时仍然使用旧值
        // uni.removeStorageSync('activeTab')
    }
})

// 页面加载时获取参数
onLoad(() => {
    /*     console.log('onLoad')
    // 从本地存储获取activeTab参数
    const storedTabIndex = uni.getStorageSync('activeTab')
    if (storedTabIndex !== undefined && storedTabIndex !== null && storedTabIndex >= 0 && storedTabIndex < menuList.length) {
        currentIndex.value = storedTabIndex
        // 清除存储的值，避免下次进入时仍然使用旧值
        uni.removeStorageSync('activeTab')
    } */
})

onHide(() => {
    console.log('onHide')
})

onUnload(() => {
    console.log('onUnload')
})

// 获取设备信息
onMounted(() => {
    console.log('onMounted')
    // #ifdef MP-WEIXIN
    try {
        const systemInfo = uni.getSystemInfoSync()
        statusBarHeight.value = systemInfo.statusBarHeight || 0

        // 获取胶囊按钮位置信息，计算导航栏高度
        const menuButtonInfo = uni.getMenuButtonBoundingClientRect()
        if (menuButtonInfo) {
            navHeight.value = menuButtonInfo.height + (menuButtonInfo.top - statusBarHeight.value) * 2
        }
    } catch (error) {
        console.error('获取系统信息失败:', error)
    }
    // #endif
})
</script>

<style scoped lang="scss">
// 自定义导航栏
.custom-nav {
    width: 100%;
    background-color: #fff;
    /*     position: fixed;
    top: 0;
    left: 0;
    z-index: 999; */
    box-sizing: border-box;

    .nav-content {
        display: flex;
        align-items: center;
        justify-content: center;
        height: 100%;

        .nav-title {
            font-size: 32rpx;
            font-weight: bold;
            color: #333;
        }
    }
}

.content {
    display: flex;
    margin-top: 40px; /* 添加顶部间距 */
}

.left-menu {
    width: 200rpx;
    background-color: #f5f5f5;
    border-right: 1rpx solid #ddd;
}

.menu-item {
    padding: 30rpx 40rpx;
    font-size: 26rpx;
    color: #333;
    text-align: center;
    border-bottom: 1rpx solid #eee;
    transition: background-color 0.3s ease;

    &.active {
        background-color: #fff;
        color: #ffcc00;
        font-weight: bold;
    }

    &:last-child {
        border-bottom: none;
    }
}

.right-content {
    flex: 1;
    padding: 0 20rpx;
    background-color: #fff;
}

.content-item {
    display: flex;
    padding: 20rpx;
    margin-bottom: 40rpx;
    border-radius: 16rpx;
    overflow: hidden;
    border: 1px solid #eee;
    .content-main {
        margin-left: 10rpx;
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        font-size: 28rpx;
    }
}

.item-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.item-image {
    flex: none;
    width: 172rpx;
    height: 172rpx;
    object-fit: cover;
}

.cart-icon {
    text-align: right;
    .price {
        color: #ffcc00;
        font-size: 30rpx;
    }
}

.cart-img {
    width: 40rpx;
    height: 40rpx;
}
</style>
