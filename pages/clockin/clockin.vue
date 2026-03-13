<template>
	<view class="page">
		<!-- 顶部区域 -->
		<view class="header">
			<view class="header-top">
				<view class="back-btn" @click="goBack">
					<uni-icons type="left" size="20" color="#fff"></uni-icons>
				</view>
				<text class="header-title">考勤打卡</text>
				<view class="header-placeholder"></view>
			</view>

			<!-- 日期和位置 -->
			<view class="header-info">
				<view class="date-info">
					<text class="date-text">{{ currentDate }}</text>
				</view>
				<view class="location-info">
					<uni-icons type="location" size="14" color="rgba(255,255,255,0.8)"></uni-icons>
					<text class="location-text">{{ location }}</text>
					<text class="location-status" :class="{success: locationSuccess}">
						{{ locationSuccess ? '已定位' : '定位中' }}
					</text>
				</view>
			</view>
		</view>

		<!-- 打卡主区域 -->
		<view class="clock-section">
			<!-- 当前时间 - 美化字体 -->
			<view class="time-display">
				<text class="time-value">{{ currentTime }}</text>
			</view>

			<!-- 打卡按钮 - 3D翻转 -->
			<view class="clock-button-area">
				<view
					class="clock-button-wrapper"
					:class="{flipping: isFlipping}"
					@click="handleClock"
				>
					<!-- 正面 - 蓝色 -->
					<view class="clock-button front">
						<view v-if="!hasClockedIn" class="clock-content">
							<text class="clock-type">签到</text>
							<text class="clock-hint">点击签到</text>
						</view>
						<view v-else class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">点击签退</text>
						</view>
					</view>
					<!-- 背面 - 绿色 -->
					<view class="clock-button back">
						<!-- 签到成功但未签退：显示签退 -->
						<view v-if="hasClockedIn && !hasClockedOut" class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">点击签退</text>
						</view>
						<!-- 签退成功：显示已完成 -->
						<view v-else-if="showCompleted" class="clock-content clocked">
							<uni-icons type="checkmarkempty" size="48" color="#fff"></uni-icons>
							<text class="clock-type">已完成</text>
						</view>
						<!-- 完成后：显示签退 -->
						<view v-else class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">点击签退</text>
						</view>
					</view>
				</view>
			</view>

			<!-- 打卡状态提示 -->
			<view class="status-tips">
				<text v-if="!hasClockedIn" class="status-tip">请完成签到</text>
				<text v-else-if="!hasClockedOut" class="status-tip">请完成签退</text>
				<text v-else class="status-tip success">今日打卡已完成</text>
			</view>
		</view>

		<!-- 打卡记录 -->
		<view class="records-section">
			<view class="section-header">
				<text class="section-title">打卡记录</text>
			</view>

			<view class="record-list" v-if="clockRecords.length > 0">
				<view class="record-item" v-for="(item, index) in clockRecords" :key="index">
					<view class="record-left">
						<view class="record-icon" :class="[item.type, item.statusClass]">
							<uni-icons :type="item.icon" size="18" color="#fff"></uni-icons>
						</view>
						<view class="record-info">
							<text class="record-title">{{ item.title }}</text>
							<text class="record-time">{{ item.time }}</text>
						</view>
					</view>
					<view class="record-right">
						<text class="record-status" :class="item.statusClass">{{ item.status }}</text>
					</view>
				</view>
			</view>

			<view class="empty-records" v-else>
				<text class="empty-text">暂无打卡记录</text>
			</view>
		</view>

		<!-- 底部信息 -->
		<view class="bottom-info">
			<view class="info-row">
				<text class="info-label">工作时间</text>
				<text class="info-value">{{ workStartTime }} - {{ workEndTime }}</text>
			</view>
			<view class="info-row">
				<text class="info-label">考勤组</text>
				<text class="info-value">默认考勤组</text>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				currentTime: '',
				currentDate: '',
				location: '正在获取位置...',
				locationSuccess: false,
				isClocking: false,
				isFlipping: false,
				showCompleted: false, // 显示已完成状态
				hasMorningClocked: false,
				hasClockedIn: false, // 签到成功
				hasClockedOut: false, // 签退成功
				morningClockTime: '',
				morningClockStatus: 'normal', // normal, abnormal
				clockRecords: [],
				// 工作时间配置
				workStartTime: '09:00',
				workEndTime: '18:00',
				// 签到时间范围（小时）
				morningStart: 6,
				morningEnd: 12,
				eveningStart: 12,
				eveningEnd: 23
			}
		},
		onLoad() {
			this.updateTime();
			this.simulateLocation();
			setInterval(() => {
				this.updateTime();
			}, 1000);
		},
		methods: {
			updateTime() {
				const now = new Date();
				this.currentTime = now.toTimeString().substring(0, 8);
				const weekDays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
				this.currentDate = `${now.getMonth() + 1}月${now.getDate()}日 ${weekDays[now.getDay()]}`;
			},

			// 检查打卡时间是否正常
			checkTimeStatus(type) {
				const now = new Date();
				const hour = now.getHours();

				if (type === 'morning') {
					// 签到：6:00-12:00 正常，其他异常
					if (hour >= this.morningStart && hour < this.morningEnd) {
						return { status: 'normal', text: '正常' };
					} else if (hour < this.morningStart) {
						return { status: 'abnormal', text: '未开放' };
					} else {
						return { status: 'abnormal', text: '迟到' };
					}
				} else {
					// 签退：12:00-23:00 正常，其他异常
					if (hour >= this.eveningStart && hour < this.eveningEnd) {
						return { status: 'normal', text: '正常' };
					} else if (hour < this.eveningStart) {
						return { status: 'abnormal', text: '未开放' };
					} else {
						return { status: 'abnormal', text: '已超时' };
					}
				}
			},
			simulateLocation() {
				setTimeout(() => {
					this.location = '北京市朝阳区某某大厦';
					this.locationSuccess = true;
				}, 1500);
			},
			goBack() {
				uni.navigateBack();
			},
			handleClock() {
				if (this.isClocking) return;

				this.isClocking = true;

				// 震动反馈
				uni.vibrateShort({
					success: () => {}
				});

				// 签到只能一次，签退可以多次
				const isMorning = !this.hasClockedIn;

				// 签退时先翻回正面再翻到背面
				if (this.hasClockedIn && this.hasClockedOut) {
					// 已经签退过了，先翻回正面
					this.isFlipping = false;
					setTimeout(() => {
						this.doClockIn(isMorning);
					}, 180);
				} else {
					this.doClockIn(isMorning);
				}
			},

			doClockIn(isMorning) {
				// 检查时间状态
				const timeResult = this.checkTimeStatus(isMorning ? 'morning' : 'evening');

				// 开始3D翻转
				this.isFlipping = true;

				// 翻转一半时更新状态
				setTimeout(() => {
					if (isMorning) {
						this.hasMorningClocked = true;
						this.hasClockedIn = true;
						this.morningClockTime = this.currentTime;
						this.morningClockStatus = timeResult.status;
						this.clockRecords.unshift({
							title: '签到',
							time: this.currentTime,
							status: timeResult.text,
							statusClass: timeResult.status,
							icon: 'arrow-up',
							type: 'morning'
						});
					} else {
						// 签退可以多次打卡，添加记录
						this.hasClockedOut = true;
						this.clockRecords.unshift({
							title: '签退',
							time: this.currentTime,
							status: timeResult.text,
							statusClass: timeResult.status,
							icon: 'arrow-down',
							type: 'evening',
							isMultiple: true
						});

						// 签退成功后，显示"已完成"然后翻回正面
						this.showCompleted = true;
						setTimeout(() => {
							this.showCompleted = false;
							this.isFlipping = false;
							this.isClocking = false;
						}, 500);
					}

					// 打卡成功提示
					uni.showToast({
						title: isMorning ? '签到成功' : '签退成功',
						icon: 'success',
						duration: 1500
					});

					// 签到成功后保持翻转状态
					if (isMorning) {
						this.isClocking = false;
					}
				}, 175);
			}
		}
	}
</script>

<style lang="scss" scoped>
	.page {
		width: 100%;
		min-height: 100vh;
		background: #F5F7FA;
	}

	/* 顶部区域 */
	.header {
		background: linear-gradient(135deg, #1890FF 0%, #36A3F5 100%);
		padding: 100rpx 30rpx 60rpx;
	}

	.header-top {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 40rpx;
	}

	.back-btn {
		width: 60rpx;
		height: 60rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.header-title {
		font-size: 36rpx;
		font-weight: 600;
		color: #fff;
	}

	.header-placeholder {
		width: 60rpx;
	}

	.header-info {
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.date-info {
		margin-bottom: 16rpx;
	}

	.date-text {
		font-size: 32rpx;
		color: #fff;
		font-weight: 500;
	}

	.location-info {
		display: flex;
		align-items: center;
	}

	.location-text {
		font-size: 24rpx;
		color: rgba(255, 255, 255, 0.8);
		margin-left: 8rpx;
	}

	.location-status {
		font-size: 22rpx;
		color: #FAAD14;
		margin-left: 16rpx;
		padding: 4rpx 12rpx;
		background: rgba(250, 173, 20, 0.2);
		border-radius: 20rpx;
	}

	.location-status.success {
		color: #52C41A;
		background: rgba(82, 196, 26, 0.2);
	}

	/* 打卡主区域 */
	.clock-section {
		background: #fff;
		margin: -30rpx 30rpx 30rpx;
		border-radius: 24rpx;
		padding: 50rpx 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.08);
	}

	/* 美化时间显示 */
	.time-display {
		text-align: center;
		margin-bottom: 50rpx;
	}

	.time-value {
		font-size: 96rpx;
		font-weight: 100;
		color: #1890FF;
		letter-spacing: 6rpx;
		font-family: 'SF Pro Display', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
		position: relative;
		display: inline-block;
		transition: color 0.3s ease;
	}

	.time-value::after {
		content: '';
		position: absolute;
		bottom: -12rpx;
		left: 50%;
		transform: translateX(-50%);
		width: 100rpx;
		height: 3rpx;
		background: linear-gradient(90deg, transparent, #1890FF, transparent);
		border-radius: 2rpx;
		opacity: 0.6;
	}

	/* 3D翻转按钮容器 */
	.clock-button-area {
		display: flex;
		justify-content: center;
		margin-bottom: 30rpx;
		perspective: 1000rpx;
		-webkit-perspective: 1000rpx;
	}

	.clock-button-wrapper {
		width: 280rpx;
		height: 280rpx;
		position: relative;
		transform-style: preserve-3d;
		-webkit-transform-style: preserve-3d;
		transition: transform 0.35s cubic-bezier(0.25, 0.46, 0.45, 0.94);
		cursor: pointer;
	}

	.clock-button-wrapper.flipping {
		transform: rotateY(180deg);
	}

	.clock-button {
		position: absolute;
		width: 100%;
		height: 100%;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		backface-visibility: hidden;
		-webkit-backface-visibility: hidden;
		transition: box-shadow 0.3s ease, opacity 0.3s ease;
	}

	/* 正面 - 蓝色 */
	.clock-button.front {
		background: linear-gradient(135deg, #1890FF 0%, #36A3F5 100%);
		box-shadow: 0 16rpx 50rpx rgba(24, 144, 255, 0.45), 0 8rpx 20rpx rgba(24, 144, 255, 0.2);
	}

	/* 正面 - 成功状态绿色 */
	.clock-button.front.success {
		background: linear-gradient(135deg, #52C41A 0%, #73D13D 100%);
		box-shadow: 0 16rpx 50rpx rgba(82, 196, 26, 0.45), 0 8rpx 20rpx rgba(82, 196, 26, 0.2);
	}

	.clock-button-wrapper:active .clock-button.front:not(.disabled) {
		box-shadow: 0 10rpx 30rpx rgba(24, 144, 255, 0.4);
	}

	.clock-button-wrapper:active .clock-button.front.success {
		box-shadow: 0 10rpx 30rpx rgba(82, 196, 26, 0.4);
	}

	/* 背面 */
	.clock-button.back {
		background: linear-gradient(135deg, #52C41A 0%, #73D13D 100%);
		box-shadow: 0 16rpx 50rpx rgba(82, 196, 26, 0.45), 0 8rpx 20rpx rgba(82, 196, 26, 0.2);
		transform: rotateY(180deg);
	}

	.clock-button.disabled {
		background: linear-gradient(135deg, #52C41A 0%, #73D13D 100%);
		box-shadow: 0 16rpx 50rpx rgba(82, 196, 26, 0.45), 0 8rpx 20rpx rgba(82, 196, 26, 0.2);
	}

	.clock-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.clock-content.clocked {
		gap: 10rpx;
	}

	.clock-type {
		font-size: 40rpx;
		font-weight: 600;
		color: #fff;
		letter-spacing: 2rpx;
	}

	.clock-hint {
		font-size: 24rpx;
		color: rgba(255, 255, 255, 0.7);
		margin-top: 12rpx;
	}

	/* 状态提示 */
	.status-tips {
		text-align: center;
	}

	.status-tip {
		font-size: 26rpx;
		color: #909399;
	}

	.status-tip.success {
		color: #52C41A;
		font-weight: 500;
	}

	/* 异常状态 */
	.record-status.abnormal {
		color: #FF4D4F;
	}

	/* 打卡记录 */
	.records-section {
		margin: 0 30rpx 30rpx;
		background: #fff;
		border-radius: 24rpx;
		padding: 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.05);
	}

	.section-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		margin-bottom: 24rpx;
	}

	.section-title {
		font-size: 30rpx;
		font-weight: 600;
		color: #303133;
	}

	.record-list {
		background: #fff;
	}

	.record-item {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 24rpx 0;
		border-bottom: 1rpx solid #F2F4F7;
	}

	.record-item:last-child {
		border-bottom: none;
	}

	.record-left {
		display: flex;
		align-items: center;
	}

	.record-icon {
		width: 56rpx;
		height: 56rpx;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 20rpx;
	}

	.record-icon.morning {
		background: linear-gradient(135deg, #52C41A 0%, #73D13D 100%);
	}

	.record-icon.evening {
		background: linear-gradient(135deg, #1890FF 0%, #36A3F5 100%);
	}

	/* 异常图标 */
	.record-icon.abnormal {
		background: linear-gradient(135deg, #FF4D4F 0%, #FF7875 100%);
	}

	.record-info {
		display: flex;
		flex-direction: column;
	}

	.record-title {
		font-size: 28rpx;
		color: #303133;
		font-weight: 500;
	}

	.record-time {
		font-size: 24rpx;
		color: #909399;
		margin-top: 4rpx;
	}

	.record-right {
		display: flex;
		align-items: center;
	}

	.record-status {
		font-size: 24rpx;
	}

	.record-status.normal {
		color: #52C41A;
	}

	.record-status.late {
		color: #FAAD14;
	}

	.empty-records {
		padding: 60rpx 0;
		text-align: center;
	}

	.empty-text {
		font-size: 26rpx;
		color: #C0C4CC;
	}

	/* 底部信息 */
	.bottom-info {
		margin: 0 30rpx 40rpx;
		background: #fff;
		border-radius: 24rpx;
		padding: 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.05);
	}

	.info-row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 16rpx 0;
	}

	.info-row:not(:last-child) {
		border-bottom: 1rpx solid #F2F4F7;
	}

	.info-label {
		font-size: 26rpx;
		color: #909399;
	}

	.info-value {
		font-size: 26rpx;
		color: #303133;
	}
</style>
