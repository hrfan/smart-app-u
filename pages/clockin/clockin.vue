<template>
	<view class="page">
		<!-- 顶部区域 -->
		<view class="header">
			<view class="header-top">
				<view class="back-btn" @click="goBack">
					<uni-icons type="left" size="20" color="#fff"></uni-icons>
				</view>
				<text class="header-title">考勤打卡</text>
				<view class="header-action" @click="showShiftPicker = true">
					<text class="shift-text">{{ currentShift.name }}</text>
					<uni-icons type="bottom" size="12" color="#fff"></uni-icons>
				</view>
			</view>

			<!-- 日期和位置 -->
			<view class="header-info">
				<view class="date-info">
					<text class="date-text">{{ currentDate }}</text>
				</view>
				<view class="location-info">
					<uni-icons type="location" size="14" color="rgba(255,255,255,0.8)"></uni-icons>
					<text class="location-text">{{ location }}</text>
					<text class="location-status" :class="locationStatusClass">
						{{ locationStatusText }}
					</text>
				</view>
			</view>
		</view>

		<!-- 打卡主区域 -->
		<view class="clock-section">
			<!-- 当前时间 -->
			<view class="time-display">
				<text class="time-value">{{ currentTime }}</text>
			</view>

			<!-- 外勤切换 -->
			<view class="outwork-toggle" @click="toggleOutwork">
				<view class="toggle-switch" :class="{active: isOutwork}">
					<view class="toggle-knob"></view>
				</view>
				<text class="toggle-label">外勤打卡</text>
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
							<text class="clock-hint">{{ isOutwork ? '外勤签到' : '点击签到' }}</text>
						</view>
						<view v-else class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">{{ isOutwork ? '外勤签退' : '点击签退' }}</text>
						</view>
					</view>
					<!-- 背面 - 绿色 -->
					<view class="clock-button back">
						<view v-if="hasClockedIn && !hasClockedOut" class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">{{ isOutwork ? '外勤签退' : '点击签退' }}</text>
						</view>
						<view v-else-if="showCompleted" class="clock-content clocked">
							<uni-icons type="checkmarkempty" size="48" color="#fff"></uni-icons>
							<text class="clock-type">已完成</text>
						</view>
						<view v-else class="clock-content">
							<text class="clock-type">签退</text>
							<text class="clock-hint">{{ isOutwork ? '外勤签退' : '点击签退' }}</text>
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

			<!-- 弹性时间提示 -->
			<view class="flex-time" v-if="flexTimeTip">
				<text class="flex-tip">{{ flexTimeTip }}</text>
			</view>
		</view>

		<!-- 打卡统计 -->
		<view class="stats-section">
			<view class="stats-header">
				<text class="stats-title">本月统计</text>
			</view>
			<view class="stats-grid">
				<view class="stat-item">
					<text class="stat-value">{{ stats.workDays }}</text>
					<text class="stat-label">工作日</text>
				</view>
				<view class="stat-item">
					<text class="stat-value">{{ stats.clockedDays }}</text>
					<text class="stat-label">已打卡</text>
				</view>
				<view class="stat-item">
					<text class="stat-value">{{ stats.normalDays }}</text>
					<text class="stat-label">正常</text>
				</view>
				<view class="stat-item">
					<text class="stat-value abnormal">{{ stats.lateDays }}</text>
					<text class="stat-label">迟到</text>
				</view>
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
							<view class="record-title-row">
								<text class="record-title">{{ item.title }}</text>
								<text v-if="item.isOutwork" class="outwork-tag">外勤</text>
							</view>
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

		<!-- 补卡申请入口 -->
		<view class="remedy-section" @click="showRemedyModal = true">
			<view class="remedy-icon">
				<uni-icons type="paperplane" size="20" color="#1890FF"></uni-icons>
			</view>
			<view class="remedy-content">
				<text class="remedy-title">补卡申请</text>
				<text class="remedy-desc">忘记打卡？提交补卡申请</text>
			</view>
			<uni-icons type="right" size="16" color="#C0C4CC"></uni-icons>
		</view>

		<!-- 底部信息 -->
		<view class="bottom-info">
			<view class="info-row">
				<text class="info-label">考勤组</text>
				<text class="info-value">{{ attendanceGroup }}</text>
			</view>
			<view class="info-row">
				<text class="info-label">部门</text>
				<text class="info-value">{{ department }}</text>
			</view>
			<view class="info-row">
				<text class="info-label">工作时间</text>
				<text class="info-value">{{ workTimeDisplay }}</text>
			</view>
			<view class="info-row">
				<text class="info-label">弹性时间</text>
				<text class="info-value">{{ flexTimeDisplay }}</text>
			</view>
		</view>

		<!-- 班次选择器 -->
		<view class="shift-picker-mask" v-if="showShiftPicker" @click="showShiftPicker = false"></view>
		<view class="shift-picker" :class="{show: showShiftPicker}">
			<view class="picker-header">
				<text class="picker-title">选择班次</text>
				<view class="picker-close" @click="showShiftPicker = false">
					<uni-icons type="close" size="20" color="#909399"></uni-icons>
				</view>
			</view>
			<view class="picker-list">
				<view
					class="picker-item"
					v-for="item in shifts"
					:key="item.id"
					:class="{active: currentShift.id === item.id}"
					@click="selectShift(item)"
				>
					<view class="picker-item-content">
						<text class="picker-item-name">{{ item.name }}</text>
						<text class="picker-item-time">{{ item.startTime }} - {{ item.endTime }}</text>
					</view>
					<uni-icons v-if="currentShift.id === item.id" type="checkmark" size="20" color="#1890FF"></uni-icons>
				</view>
			</view>
		</view>

		<!-- 补卡申请弹窗 -->
		<view class="modal-mask" v-if="showRemedyModal" @click="showRemedyModal = false"></view>
		<view class="remedy-modal" :class="{show: showRemedyModal}">
			<view class="modal-header">
				<text class="modal-title">补卡申请</text>
				<view class="modal-close" @click="showRemedyModal = false">
					<uni-icons type="close" size="20" color="#909399"></uni-icons>
				</view>
			</view>
			<view class="modal-body">
				<view class="form-item">
					<text class="form-label">补卡类型</text>
					<view class="form-picker">
						<picker :range="remedyTypes" @change="onRemedyTypeChange">
							<view class="picker-text">
								{{ remedyType }}
								<uni-icons type="bottom" size="14" color="#909399"></uni-icons>
							</view>
						</picker>
					</view>
				</view>
				<view class="form-item">
					<text class="form-label">补卡时间</text>
					<view class="form-picker">
						<picker mode="time" :start="remedyStartTime" :end="remedyEndTime" @change="onRemedyTimeChange">
							<view class="picker-text">
								{{ remedyTime }}
								<uni-icons type="bottom" size="14" color="#909399"></uni-icons>
							</view>
						</picker>
					</view>
				</view>
				<view class="form-item">
					<text class="form-label">补卡原因</text>
					<textarea class="form-textarea" v-model="remedyReason" placeholder="请输入补卡原因" />
				</view>
			</view>
			<view class="modal-footer">
				<view class="btn-cancel" @click="showRemedyModal = false">取消</view>
				<view class="btn-submit" @click="submitRemedy">提交申请</view>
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
				locationAbnormal: false,
				isClocking: false,
				isFlipping: false,
				showCompleted: false,
				isOutwork: false,
				hasClockedIn: false,
				hasClockedOut: false,
				clockRecords: [],

				// 考勤信息
				attendanceGroup: '默认考勤组',
				department: '技术部',

				// 班次配置
				shifts: [
					{ id: 1, name: '标准班', startTime: '09:00', endTime: '18:00', flexMinutes: 30 },
					{ id: 2, name: '早班', startTime: '08:00', endTime: '17:00', flexMinutes: 30 },
					{ id: 3, name: '晚班', startTime: '10:00', endTime: '19:00', flexMinutes: 30 },
					{ id: 4, name: '弹性班', startTime: '09:30', endTime: '18:30', flexMinutes: 60 }
				],
				currentShift: { id: 1, name: '标准班', startTime: '09:00', endTime: '18:00', flexMinutes: 30 },
				showShiftPicker: false,

				// 打卡统计
				stats: {
					workDays: 22,
					clockedDays: 15,
					normalDays: 14,
					lateDays: 1
				},

				// 补卡申请
				showRemedyModal: false,
				remedyTypes: ['签到补卡', '签退补卡'],
				remedyType: '签到补卡',
				remedyTime: '09:00',
				remedyReason: ''
			}
		},
		computed: {
			locationStatusClass() {
				if (!this.locationSuccess) return '';
				if (this.locationAbnormal) return 'abnormal';
				return 'success';
			},
			locationStatusText() {
				if (!this.locationSuccess) return '定位中...';
				if (this.locationAbnormal) return '位置异常';
				return '已定位';
			},
			workTimeDisplay() {
				return `${this.currentShift.startTime} - ${this.currentShift.endTime}`;
			},
			flexTimeDisplay() {
				return `迟到容忍 ${this.currentShift.flexMinutes} 分钟`;
			},
			flexTimeTip() {
				const now = new Date();
				const hour = now.getHours();
				const minute = now.getMinutes();
				const currentMinutes = hour * 60 + minute;
				const [startHour, startMin] = this.currentShift.startTime.split(':').map(Number);
				const flexStart = startHour * 60 + startMin - this.currentShift.flexMinutes;

				if (!this.hasClockedIn && currentMinutes >= flexStart && currentMinutes < startHour * 60 + startMin) {
					return `弹性时间内，迟到最多容忍${this.currentShift.flexMinutes}分钟`;
				}
				return '';
			},
			remedyStartTime() {
				return '06:00';
			},
			remedyEndTime() {
				return '23:59';
			}
		},
		onLoad() {
			this.updateTime();
			this.simulateLocation();
			this.loadStats();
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

			simulateLocation() {
				setTimeout(() => {
					this.location = '北京市朝阳区某某大厦';
					this.locationSuccess = true;
					// 模拟位置异常（在某些情况下）
					// this.locationAbnormal = true;
				}, 1500);
			},

			loadStats() {
				// 模拟加载统计数据
			},

			toggleOutwork() {
				this.isOutwork = !this.isOutwork;
			},

			selectShift(shift) {
				this.currentShift = shift;
				this.showShiftPicker = false;
			},

			checkTimeStatus(type) {
				const now = new Date();
				const hour = now.getHours();
				const minute = now.getMinutes();
				const currentMinutes = hour * 60 + minute;

				const [startHour, startMin] = this.currentShift.startTime.split(':').map(Number);
				const [endHour, endMin] = this.currentShift.endTime.split(':').map(Number);
				const flexStart = startHour * 60 + startMin - this.currentShift.flexMinutes;
				const flexEnd = endHour * 60 + endMin;

				if (type === 'morning') {
					// 签到检查
					if (currentMinutes >= flexStart && currentMinutes < startHour * 60 + startMin) {
						return { status: 'normal', text: '正常' };
					} else if (currentMinutes < flexStart) {
						return { status: 'abnormal', text: '未开放' };
					} else if (currentMinutes < startHour * 60 + startMin) {
						return { status: 'abnormal', text: '迟到' };
					} else {
						return { status: 'abnormal', text: '迟到' };
					}
				} else {
					// 签退检查
					if (currentMinutes >= startHour * 60 + startMin && currentMinutes < flexEnd) {
						return { status: 'normal', text: '正常' };
					} else if (currentMinutes < startHour * 60 + startMin) {
						return { status: 'abnormal', text: '未开放' };
					} else {
						return { status: 'abnormal', text: '已超时' };
					}
				}
			},

			goBack() {
				uni.navigateBack();
			},

			handleClock() {
				if (this.isClocking) return;

				this.isClocking = true;

				uni.vibrateShort({ success: () => {} });

				const isMorning = !this.hasClockedIn;

				if (this.hasClockedIn && this.hasClockedOut) {
					this.isFlipping = false;
					setTimeout(() => {
						this.doClockIn(isMorning);
					}, 180);
				} else {
					this.doClockIn(isMorning);
				}
			},

			doClockIn(isMorning) {
				const timeResult = this.checkTimeStatus(isMorning ? 'morning' : 'evening');

				this.isFlipping = true;

				setTimeout(() => {
					const record = {
						title: isMorning ? '签到' : '签退',
						time: this.currentTime,
						status: timeResult.text,
						statusClass: timeResult.status,
						icon: isMorning ? 'arrow-up' : 'arrow-down',
						type: isMorning ? 'morning' : 'evening',
						isOutwork: this.isOutwork
					};

					if (isMorning) {
						this.hasClockedIn = true;
						this.clockRecords.unshift(record);
					} else {
						this.hasClockedOut = true;
						this.clockRecords.unshift(record);

						this.showCompleted = true;
						setTimeout(() => {
							this.showCompleted = false;
							this.isFlipping = false;
							this.isClocking = false;
						}, 500);
					}

					uni.showToast({
						title: isMorning ? '签到成功' : '签退成功',
						icon: 'success',
						duration: 1500
					});

					if (isMorning) {
						this.isClocking = false;
					}
				}, 175);
			},

			onRemedyTypeChange(e) {
				this.remedyType = this.remedyTypes[e.detail.value];
			},

			onRemedyTimeChange(e) {
				this.remedyTime = e.detail.value;
			},

			submitRemedy() {
				if (!this.remedyReason) {
					uni.showToast({ title: '请输入补卡原因', icon: 'none' });
					return;
				}
				uni.showToast({ title: '申请已提交', icon: 'success' });
				this.showRemedyModal = false;
				this.remedyReason = '';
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

	.back-btn, .header-action {
		width: 120rpx;
		height: 60rpx;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.header-action {
		color: #fff;
		font-size: 26rpx;
	}

	.shift-text {
		margin-right: 4rpx;
	}

	.header-title {
		font-size: 36rpx;
		font-weight: 600;
		color: #fff;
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

	.location-status.abnormal {
		color: #FF4D4F;
		background: rgba(255, 77, 79, 0.2);
	}

	/* 打卡主区域 */
	.clock-section {
		background: #fff;
		margin: -30rpx 30rpx 30rpx;
		border-radius: 24rpx;
		padding: 50rpx 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.08);
	}

	.time-display {
		text-align: center;
		margin-bottom: 30rpx;
	}

	.time-value {
		font-size: 96rpx;
		font-weight: 100;
		color: #1890FF;
		letter-spacing: 6rpx;
		font-family: 'SF Pro Display', -apple-system, BlinkMacSystemFont, sans-serif;
		position: relative;
		display: inline-block;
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

	/* 外勤切换 */
	.outwork-toggle {
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 30rpx;
	}

	.toggle-switch {
		width: 88rpx;
		height: 48rpx;
		background: #E0E0E0;
		border-radius: 24rpx;
		position: relative;
		transition: background 0.3s;
	}

	.toggle-switch.active {
		background: #1890FF;
	}

	.toggle-knob {
		width: 44rpx;
		height: 44rpx;
		background: #fff;
		border-radius: 50%;
		position: absolute;
		top: 2rpx;
		left: 2rpx;
		transition: transform 0.3s;
		box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.15);
	}

	.toggle-switch.active .toggle-knob {
		transform: translateX(40rpx);
	}

	.toggle-label {
		font-size: 26rpx;
		color: #606266;
		margin-left: 16rpx;
	}

	/* 3D翻转按钮 */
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
	}

	.clock-button.front {
		background: linear-gradient(135deg, #1890FF 0%, #36A3F5 100%);
		box-shadow: 0 16rpx 50rpx rgba(24, 144, 255, 0.45);
	}

	.clock-button.back {
		background: linear-gradient(135deg, #52C41A 0%, #73D13D 100%);
		box-shadow: 0 16rpx 50rpx rgba(82, 196, 26, 0.45);
		transform: rotateY(180deg);
	}

	.clock-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
	}

	.clock-type {
		font-size: 40rpx;
		font-weight: 600;
		color: #fff;
	}

	.clock-hint {
		font-size: 24rpx;
		color: rgba(255, 255, 255, 0.7);
		margin-top: 12rpx;
	}

	.status-tips {
		text-align: center;
		margin-bottom: 16rpx;
	}

	.status-tip {
		font-size: 26rpx;
		color: #909399;
	}

	.status-tip.success {
		color: #52C41A;
		font-weight: 500;
	}

	.flex-time {
		text-align: center;
	}

	.flex-tip {
		font-size: 22rpx;
		color: #FAAD14;
	}

	/* 统计区域 */
	.stats-section {
		margin: 0 30rpx 30rpx;
		background: #fff;
		border-radius: 24rpx;
		padding: 30rpx;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.05);
	}

	.stats-header {
		margin-bottom: 24rpx;
	}

	.stats-title {
		font-size: 30rpx;
		font-weight: 600;
		color: #303133;
	}

	.stats-grid {
		display: flex;
		justify-content: space-between;
	}

	.stat-item {
		flex: 1;
		text-align: center;
	}

	.stat-value {
		font-size: 40rpx;
		font-weight: 600;
		color: #1890FF;
		display: block;
	}

	.stat-value.abnormal {
		color: #FF4D4F;
	}

	.stat-label {
		font-size: 24rpx;
		color: #909399;
		margin-top: 8rpx;
		display: block;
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

	.record-icon.abnormal {
		background: linear-gradient(135deg, #FF4D4F 0%, #FF7875 100%);
	}

	.record-info {
		display: flex;
		flex-direction: column;
	}

	.record-title-row {
		display: flex;
		align-items: center;
	}

	.record-title {
		font-size: 28rpx;
		color: #303133;
		font-weight: 500;
	}

	.outwork-tag {
		font-size: 20rpx;
		color: #FAAD14;
		background: rgba(250, 173, 20, 0.15);
		padding: 2rpx 8rpx;
		border-radius: 4rpx;
		margin-left: 8rpx;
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

	.record-status.abnormal {
		color: #FF4D4F;
	}

	.empty-records {
		padding: 60rpx 0;
		text-align: center;
	}

	.empty-text {
		font-size: 26rpx;
		color: #C0C4CC;
	}

	/* 补卡申请入口 */
	.remedy-section {
		margin: 0 30rpx 30rpx;
		background: #fff;
		border-radius: 24rpx;
		padding: 30rpx;
		display: flex;
		align-items: center;
		box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.05);
	}

	.remedy-icon {
		width: 80rpx;
		height: 80rpx;
		background: rgba(24, 144, 255, 0.1);
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-right: 20rpx;
	}

	.remedy-content {
		flex: 1;
	}

	.remedy-title {
		font-size: 28rpx;
		color: #303133;
		font-weight: 500;
		display: block;
	}

	.remedy-desc {
		font-size: 24rpx;
		color: #909399;
		margin-top: 4rpx;
		display: block;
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

	/* 班次选择器 */
	.shift-picker-mask {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		z-index: 100;
	}

	.shift-picker {
		position: fixed;
		left: 0;
		right: 0;
		bottom: 0;
		background: #fff;
		border-radius: 24rpx 24rpx 0 0;
		transform: translateY(100%);
		transition: transform 0.3s;
		z-index: 101;
	}

	.shift-picker.show {
		transform: translateY(0);
	}

	.picker-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx;
		border-bottom: 1rpx solid #F2F4F7;
	}

	.picker-title {
		font-size: 32rpx;
		font-weight: 600;
		color: #303133;
	}

	.picker-close {
		padding: 10rpx;
	}

	.picker-list {
		padding: 20rpx 30rpx;
		max-height: 600rpx;
	}

	.picker-item {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 24rpx;
		border-radius: 16rpx;
		margin-bottom: 16rpx;
		background: #F5F7FA;
	}

	.picker-item.active {
		background: rgba(24, 144, 255, 0.1);
		border: 2rpx solid #1890FF;
	}

	.picker-item-content {
		display: flex;
		flex-direction: column;
	}

	.picker-item-name {
		font-size: 28rpx;
		color: #303133;
		font-weight: 500;
	}

	.picker-item-time {
		font-size: 24rpx;
		color: #909399;
		margin-top: 4rpx;
	}

	/* 补卡弹窗 */
	.modal-mask {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		z-index: 100;
	}

	.remedy-modal {
		position: fixed;
		left: 30rpx;
		right: 30rpx;
		top: 50%;
		transform: translateY(-50%) scale(0);
		background: #fff;
		border-radius: 24rpx;
		transition: transform 0.3s;
		z-index: 101;
	}

	.remedy-modal.show {
		transform: translateY(-50%) scale(1);
	}

	.modal-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 30rpx;
		border-bottom: 1rpx solid #F2F4F7;
	}

	.modal-title {
		font-size: 32rpx;
		font-weight: 600;
		color: #303133;
	}

	.modal-close {
		padding: 10rpx;
	}

	.modal-body {
		padding: 30rpx;
	}

	.form-item {
		margin-bottom: 30rpx;
	}

	.form-label {
		font-size: 26rpx;
		color: #606266;
		display: block;
		margin-bottom: 12rpx;
	}

	.form-picker {
		background: #F5F7FA;
		border-radius: 12rpx;
		padding: 20rpx 24rpx;
	}

	.picker-text {
		display: flex;
		align-items: center;
		justify-content: space-between;
		font-size: 28rpx;
		color: #303133;
	}

	.form-textarea {
		width: 100%;
		height: 160rpx;
		background: #F5F7FA;
		border-radius: 12rpx;
		padding: 20rpx 24rpx;
		font-size: 28rpx;
		box-sizing: border-box;
	}

	.modal-footer {
		display: flex;
		border-top: 1rpx solid #F2F4F7;
	}

	.btn-cancel, .btn-submit {
		flex: 1;
		text-align: center;
		padding: 30rpx 0;
		font-size: 30rpx;
	}

	.btn-cancel {
		color: #606266;
		border-right: 1rpx solid #F2F4F7;
	}

	.btn-submit {
		color: #1890FF;
		font-weight: 500;
	}
</style>
