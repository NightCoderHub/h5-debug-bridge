<template>
	<view class="container">
		<view class="header">
			<text class="title">H5 - 小程序 Web-View 通信</text>
			<text class="env-text">当前环境：{{ envText }}</text>
		</view>

		<!-- 向小程序发送消息 -->
		<view class="section">
			<text class="section-title">向小程序发送消息</text>
			<input class="input" v-model="message" placeholder="输入要发送的消息" />
			<button class="btn" @click="sendAndBack">postMessage 发送消息</button>
		</view>

		<!-- 页面导航 -->
		<view class="section">
			<text class="section-title">页面导航（调用小程序页面跳转）</text>
			<button class="btn" @click="goNavigate">navigateTo 跳转新页面</button>
			<button class="btn" @click="goBack">navigateBack 返回上一页</button>
			<button class="btn" @click="goSwitchTab">switchTab 切换Tab</button>
			<button class="btn" @click="goReLaunch">reLaunch 重启应用</button>
			<button class="btn" @click="goRedirect">redirectTo 重定向</button>
		</view>
	</view>
</template>

<script>
// 获取 webview SDK（在 index.html 中保存的引用，避免被框架 uni 对象覆盖）
const webView = window.__uniWebView || {}

/**
 * 等待微信环境就绪（WeixinJSBridge 注入完成）
 * 非微信环境则立即执行
 */
function onBridgeReady(callback) {
	if (/miniProgram/i.test(navigator.userAgent)) {
		// 在小程序 web-view 中，等待桥接就绪
		if (window.WeixinJSBridge && window.WeixinJSBridge.invoke) {
			callback()
		} else {
			document.addEventListener('WeixinJSBridgeReady', callback, false)
		}
	} else {
		callback()
	}
}

export default {
	data() {
		return {
			message: '',
			envText: '检测中...'
		}
	},
	onReady() {
		onBridgeReady(() => {
			this.getEnvironment()
		})
	},
	methods: {
		// 获取当前运行环境
		getEnvironment() {
			webView.getEnv((res) => {
				console.log('getEnv res:', res)
				if (res.miniprogram || res.miniProgram) {
					this.envText = '微信小程序'
				} else if (res.plus) {
					this.envText = 'App (HTML5+)'
				} else {
					this.envText = 'H5 浏览器'
				}
			})
		},

		// 向小程序发送消息（小程序端在 web-view 的 @message 事件中接收）
		sendMsg() {
			if (!this.message) {
				uni.showToast({ title: '请输入消息', icon: 'none' })
				return
			}
			webView.postMessage({
				data: {
					action: 'userMessage',
					content: this.message,
					timestamp: Date.now()
				}
			})
			uni.showToast({ title: '消息已发送', icon: 'success' })
			this.message = ''
		},

		// H5 端：发消息 + 触发返回，小程序就能立刻收到
		sendAndBack() {
			webView.postMessage({
				data: { action: 'userMessage', content: this.message, timestamp: Date.now() }
			})
			// postMessage 后紧跟 navigateBack，消息会在后退时送达
			webView.navigateBack({ delta: 1 })
		},

		// 跳转到小程序的新页面
		goNavigate() {
			webView.navigateTo({ url: '/pages/detail/detail?mode=1' })
		},

		// 返回上一页
		goBack() {
			webView.navigateBack({ delta: 1 })
		},

		// 切换到 tabBar 页面
		goSwitchTab() {
			webView.switchTab({ url: '/pages/me/me' })
		},

		// 关闭所有页面并跳转
		goReLaunch() {
			webView.reLaunch({ url: '/pages/index/index' })
		},

		// 关闭当前页面并跳转
		goRedirect() {
			webView.redirectTo({ url: '/pages/detail/detail' })
		}
	}
}
</script>

<style scoped>
.container {
	padding: 30rpx;
	background-color: #f5f5f5;
	min-height: 100vh;
}

.header {
	text-align: center;
	margin-bottom: 40rpx;
}

.title {
	font-size: 36rpx;
	font-weight: bold;
	color: #333;
	display: block;
	margin-bottom: 16rpx;
}

.env-text {
	font-size: 26rpx;
	color: #07c160;
	background: #e8f8ee;
	padding: 8rpx 24rpx;
	border-radius: 20rpx;
}

.section {
	background: #fff;
	border-radius: 16rpx;
	padding: 30rpx;
	margin-bottom: 30rpx;
}

.section-title {
	font-size: 30rpx;
	font-weight: bold;
	color: #333;
	margin-bottom: 24rpx;
	display: block;
}

.input {
	border: 1px solid #ddd;
	border-radius: 8rpx;
	padding: 16rpx 20rpx;
	font-size: 28rpx;
	margin-bottom: 20rpx;
}

.btn {
	margin-bottom: 16rpx;
	font-size: 28rpx;
	background-color: #07c160;
	color: #fff;
	border-radius: 8rpx;
}

.btn:last-child {
	margin-bottom: 0;
}
</style>
