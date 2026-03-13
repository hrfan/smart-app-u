<template>
	<view class="tabbar-container">
		<!-- 页面内容 -->
		<view class="tabbar-page flex1" v-if="list['home'].is" :style="{display: currentTab === 'home' ? '' : 'none'}">
			<view class="page-content">
				<text class="page-title">首页</text>
			</view>
		</view>
		<view class="tabbar-page flex1" v-if="list['message'].is" :style="{display: currentTab === 'message' ? '' : 'none'}">
			<view class="page-content">
				<text class="page-title">消息</text>
			</view>
		</view>
		<view class="tabbar-page flex1" v-if="list['work'].is" :style="{display: currentTab === 'work' ? '' : 'none'}">
			<view class="page-content">
				<text class="page-title">工作</text>
			</view>
		</view>
		<view class="tabbar-page flex1" v-if="list['mine'].is" :style="{display: currentTab === 'mine' ? '' : 'none'}">
			<view class="page-content">
				<text class="page-title">我的</text>
			</view>
		</view>

		<!-- 自定义Tabbar -->
		<view class="flex_r fj_a pan-tabbar">
			<!-- 装饰元素 -->
			<view class="str01" :class="{moveUpDown01:isTransition}" :style="{...style01}"></view>
			<view class="str02" :class="{moveUpDown02:isTransition}" :style="{...style02}"></view>
			<view class="str03" :class="{moveUpDown03:isTransition}" :style="{...style03}"></view>

			<!-- Tabbar项 -->
			<view
				class="flex_c_c tabbar-item"
				v-for="(item, key) in list"
				:key="key"
				:id="key"
				@click="onTabbar(item, key)"
			>
				<view class="tabbar-icon" :class="{tabbar_icon_active: currentTab === key}">
					<view class="tabbar-icon-img" :class="{tabbar_icon_img: currentTab === key}">
						<image class="wh_100" :src="item.onIcon" mode="scaleToFill"></image>
					</view>
					<view class="tabbar-icon-img" :class="{tabbar_icon_img: currentTab !== key}">
						<image class="wh_100" :src="item.offIcon" mode="scaleToFill"></image>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	import homeOn from '@/static/tabbar/icon-a1.png';
	import homeOff from '@/static/tabbar/icon-a2.jpg';
	import msgOn from '@/static/tabbar/icon-b1.png';
	import msgOff from '@/static/tabbar/icon-b2.png';
	import workOn from '@/static/tabbar/icon-c1.png';
	import workOff from '@/static/tabbar/icon-c2.png';
	import mineOn from '@/static/tabbar/icon-d1.png';
	import mineOff from '@/static/tabbar/icon-d2.png';

	// 节流函数 - 使用全局变量
	let timer;
	let flag;
	const transitionDuration = 600;
	const tabbarItemWidth = 36;

	export default {
		data() {
			return {
				currentTab: 'home',
				isTransition: false,
				strLeft01: 0,
				strLeft02: 0,
				strLeft03: 0,
				list: {
					home: {
						is: true,
						title: '首页',
						onIcon: homeOn,
						offIcon: homeOff,
						strLeft01: 5,
						strLeft02: -5.5,
						strLeft03: -5,
						style01: { borderRadius: '3px', top: '15px', width: '6px', height: '6px' },
						style02: { borderRadius: '2px', top: '26px', width: '9px', height: '3px' },
						style03: { borderRadius: '4px 4px 0 0', top: '32px', width: '8px', height: '10px' }
					},
					message: {
						is: false,
						title: '消息',
						onIcon: msgOn,
						offIcon: msgOff,
						strLeft01: -11,
						strLeft02: -3,
						strLeft03: 5,
						style01: { borderRadius: '4px', top: '25px', width: '5px', height: '5px' },
						style02: { borderRadius: '4px', top: '25px', width: '5px', height: '5px' },
						style03: { borderRadius: '4px', top: '25px', width: '5px', height: '5px' }
					},
					work: {
						is: false,
						title: '工作',
						onIcon: workOn,
						offIcon: workOff,
						strLeft01: -3,
						strLeft02: -7,
						strLeft03: -5,
						style01: { borderRadius: '4px 4px 0 0', top: '12px', width: '6px', height: '5px' },
						style02: { borderRadius: '2px', top: '43px', width: '14px', height: '3px' },
						style03: { borderRadius: '5px 5px 0 0', top: '31px', width: '10px', height: '8px' }
					},
					mine: {
						is: false,
						title: '我的',
						onIcon: mineOn,
						offIcon: mineOff,
						strLeft01: -5,
						strLeft02: 3,
						strLeft03: -5.5,
						style01: { borderRadius: '4px', top: '21px', width: '3px', height: '6px' },
						style02: { borderRadius: '4px', top: '21px', width: '3px', height: '6px' },
						style03: { zIndex: '98', borderRadius: '0 0 5px 5px', top: '29px', width: '11px', height: '5px' }
					}
				}
			}
		},
		computed: {
			style01() {
				return { left: `${this.strLeft01}px`, ...this.list[this.currentTab].style01 };
			},
			style02() {
				return { left: `${this.strLeft02}px`, ...this.list[this.currentTab].style02 };
			},
			style03() {
				return { left: `${this.strLeft03}px`, ...this.list[this.currentTab].style03 };
			}
		},
		onLoad() {
			this.$nextTick(() => {
				this.getDemRefAll({
					selector: '.tabbar-item',
					success: (e) => {
						this.init(e);
					}
				});
			});
		},
		methods: {
			init(e) {
				e.forEach((item) => {
					this.list[item.id].style = item;
				});
				const item = this.list[this.currentTab];
				this.onTabbar(item, this.currentTab);
			},
			onTabbar(item, key) {
				this.throttle(() => {
					this.switchTabbarPage(key);
					this.currentTab = key;
					let left = item.style.left + (tabbarItemWidth / 2);
					this.strLeft01 = left + item.strLeft01;
					this.strLeft02 = left + item.strLeft02;
					this.strLeft03 = left + item.strLeft03;
					this.isTransition = true;
					setTimeout(() => {
						this.isTransition = false;
					}, transitionDuration);
				}, transitionDuration);
			},
			switchTabbarPage(key) {
				if (this.currentTab === key) return;
				const selectPageFlag = this.list[key].is;
				if (selectPageFlag === undefined) return;
				if (selectPageFlag === false) {
					this.list[key].is = true;
				}
			},
			// 获取元素位置
			getDemRefAll(e) {
				const {
					selector,
					success = () => {}
				} = e;
				return new Promise((r) => {
					let view = uni.createSelectorQuery().selectAll(selector);
					view.boundingClientRect((ref) => {
						success(ref);
						r(ref);
					}).exec();
				});
			},
			// 节流函数
			throttle(func, wait = 500, immediate = true) {
				if (immediate) {
					if (!flag) {
						flag = true;
						typeof func === 'function' && func();
						timer = setTimeout(() => {
							flag = false;
						}, wait);
					}
				} else if (!flag) {
					flag = true;
					timer = setTimeout(() => {
						flag = false;
						typeof func === 'function' && func();
					}, wait);
				}
			}
		}
	};
</script>

<style lang="scss" scoped>
	.tabbar-container {
		width: 100%;
		height: 100vh;
		background-color: #f5f5f5;
		display: flex;
		flex-direction: column;
	}

	.tabbar-page {
		width: 100%;
		height: 0;
		overflow: hidden;
	}

	.page-content {
		width: 100%;
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.page-title {
		font-size: 36rpx;
		color: #333;
	}

	/* Tabbar样式 */
	.pan-tabbar {
		position: relative;
		z-index: 100;
		width: 100%;
		box-sizing: border-box;
		background-color: #fff;
		padding-top: 20rpx;
		padding-bottom: calc(constant(safe-area-inset-bottom) + 20rpx);
		padding-bottom: calc(env(safe-area-inset-bottom) + 20rpx);
	}

	.str01, .str02, .str03 {
		position: absolute;
		z-index: 2;
		transition: all 0.6s;
	}

	.str01 { background-color: #6937f8; }
	.str02 { background-color: #ff763f; }
	.str03 { background-color: #fbd43f; }

	.moveUpDown01 { animation: moveUpDown01 0.6s; }
	.moveUpDown02 { animation: moveUpDown02 0.4s; }
	.moveUpDown03 { animation: moveUpDown03 0.2s; }

	.tabbar-item {
		width: 36px;
		height: 36px;
	}

	.tabbar-icon {
		position: relative;
		width: 36px;
		height: 36px;
	}

	.tabbar-icon-img {
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		opacity: 0;
		transition: all 0.4s;
	}

	.tabbar_icon_img {
		opacity: 1;
	}

	.tabbar_icon_active {
		animation: jelly 0.4s ease-in-out;
	}

	@keyframes jelly {
		0%, 100% { transform: scale(1); }
		25% { transform: scale(0.9); }
		50% { transform: scale(1.05); }
		75% { transform: scale(0.95); }
	}

	@keyframes moveUpDown01 {
		0% { transform: translateY(0); }
		50% { transform: translateY(-50px); }
		100% { transform: translateY(0); }
	}

	@keyframes moveUpDown02 {
		0% { transform: translateY(0); }
		50% { transform: translateY(-40px); }
		100% { transform: translateY(0); }
	}

	@keyframes moveUpDown03 {
		0% { transform: translateY(0); }
		50% { transform: translateY(-30px); }
		100% { transform: translateY(0); }
	}

	/* 通用样式 */
	.flex_r { display: flex; flex-direction: row; }
	.flex_c { display: flex; flex-direction: column; }
	.flex_c_c { display: flex; flex-direction: column; align-items: center; justify-content: center; }
	.flex1 { flex: 1; }
	.fj_a { justify-content: space-around; }
	.wh_100 { width: 100%; height: 100%; }
</style>
