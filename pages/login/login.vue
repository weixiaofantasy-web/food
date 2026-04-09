<template>
	<view class="wrap">
		<view class="wrap__image">
			<u-image src="/static/logo.jpg" width="150" height="150" border-radius="500"></u-image>
		</view>
		<view class="wrap__title">成为会员，立享更多优惠福利</view>
		<view class="wrap__desc">手机号验证登录</view>

		<view class="input-box">
			<input v-model="phone" placeholder="请输入手机号" />
		</view>

		<view class="code-box">
			<input v-model="code" placeholder="请输入验证码" />
			<button @click="sendCode" :disabled="disabled">{{ codeText }}</button>
		</view>

		<view class="login-btn" @click="login">登录</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			phone: '',
			code: '',
			codeText: '获取验证码',
			disabled: false,
			time: 60
		}
	},
	methods: {
		async sendCode() {
			if (!this.phone) {
				uni.showToast({ title: '请输入手机号', icon: 'none' })
				return
			}
			const { data } = await uni.request({
				url: 'https://api.wesiofantasy.com/api/login/sendCode',
				method: 'POST',
				data: { phone: this.phone }
			})
			if (data.code === 200) {
				uni.showToast({ title: data.msg })
				this.startTimer()
			}
		},
		startTimer() {
			this.disabled = true
			let timer = setInterval(() => {
				this.time--
				this.codeText = this.time + '秒'
				if (this.time <= 0) {
					clearInterval(timer)
					this.disabled = false
					this.codeText = '获取验证码'
				}
			}, 1000)
		},
		async login() {
			if (!this.phone || !this.code) {
				uni.showToast({ title: '请完整填写', icon: 'none' })
				return
			}
			uni.showLoading({ title: '登录中...' })

			const { data } = await uni.request({
				url: 'https://api.wesiofantasy.com/api/login/smsLogin',
				method: 'POST',
				data: {
					phone: this.phone,
					code: this.code
				}
			})

			uni.hideLoading()
			if (data.code === 200) {
				uni.setStorageSync('token', data.token)
				uni.setStorageSync('userInfo', data.user)
				uni.showToast({ title: '登录成功' })
				setTimeout(() => {
					uni.switchTab({ url: '/pages/home/home' })
				}, 1500)
			} else {
				uni.showToast({ title: data.msg, icon: 'none' })
			}
		}
	}
}
</script>

<style lang="scss" scoped>
.wrap {
	padding: 60rpx 30rpx;
	display: flex;
	flex-direction: column;
	align-items: center;
}
.wrap__image {
	margin-bottom: 30rpx;
}
.wrap__title {
	font-size: 32rpx;
	font-weight: bold;
	margin-bottom: 10rpx;
}
.wrap__desc {
	font-size: 26rpx;
	color: #999;
	margin-bottom: 40rpx;
}

.input-box {
	width: 100%;
	height: 80rpx;
	border: 1rpx solid #eee;
	border-radius: 10rpx;
	padding: 0 20rpx;
	margin-bottom: 20rpx;
}
.input-box input {
	width: 100%;
	height: 100%;
	font-size: 28rpx;
}

.code-box {
	width: 100%;
	height: 80rpx;
	border: 1rpx solid #eee;
	border-radius: 10rpx;
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 0 20rpx;
	margin-bottom: 40rpx;
}
.code-box input {
	width: 60%;
	font-size: 28rpx;
}
.code-box button {
	font-size: 24rpx;
	color: #007aff;
	background: none;
	border: none;
}

.login-btn {
	width: 100%;
	height: 80rpx;
	background: #007aff;
	color: #fff;
	border-radius: 10rpx;
	display: flex;
	align-items: center;
	justify-content: center;
	font-size: 30rpx;
}
</style>