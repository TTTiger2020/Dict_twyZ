<template>
	<view class="container">
		<!-- 顶部进度条 -->
		<view class="header">
			<text>当前进度：{{ currentPage }} / {{ totalPages }} 页</text>
			<text class="total-count">共 {{ totalWords }} 词</text>
		</view>

		<!-- 单词列表区域 -->
		<scroll-view scroll-y class="word-list">
			<view class="word-item" v-for="(item, index) in currentList" :key="index">
				<!-- 第一列：单词 -->
				<view class="col-word">
					<text class="word-text">{{ item.word }}</text>
				</view>
				
				<!-- 第二列：发音 (点击发声) -->
				<view class="col-sound" @click="playSound(item.word)">
					<text class="sound-icon">🔊</text>
					<text class="phonetic-text">{{ item.phonetic }}</text>
				</view>
				
				<!-- 第三列：中文意思 -->
				<view class="col-meaning">
					<text class="meaning-text">{{ item.meaning }}</text>
				</view>
			</view>
		</scroll-view>

		<!-- 底部翻页控制 -->
		<view class="footer">
			<button class="btn" :disabled="currentPage === 1" @click="prevPage">上一页</button>
			<button class="btn" :disabled="currentPage === totalPages" @click="nextPage">下一页</button>
			<button class="btn-reset" @click="resetProgress">重置进度</button>
		</view>
	</view>
</template>

<script>
	import wordsData from '@/static/words.js'
	export default {
		data() {
			return {
				allWords: [], // 存放所有单词
				currentPage: 1, // 当前页码
				pageSize: 20,   // 每页 20 个
				totalWords: 0,
				totalPages: 0,
				currentList: [] // 当前页显示的单词
			}
		},
		onLoad() {
			this.loadWords();
		},
		methods: {
			// 1. 加载数据
            loadWords() {
                console.log('开始加载单词...');
                console.log('数据长度:', wordsData.length);
                console.log('第一条数据:', wordsData[0]);
                
                // 数据校验
                if (!wordsData || !Array.isArray(wordsData) || wordsData.length === 0) {
                    uni.showToast({ title: '单词数据为空', icon: 'none' });
                    return;
                }
                
                this.initData(wordsData);
            },
			// loadWords() {
			// 	// 这里模拟加载，实际开发中建议使用 uni.request 读取本地 json 或网络接口
			// 	// 为了演示，我在这里硬编码几个单词，请你替换为读取 static/words.json 的逻辑
			// 	// 读取本地 json 文件示例：
			// 	uni.request({
			// 		url: '/static/words.json',
			// 		success: (res) => {
			// 			this.initData(res.data);
			// 		}
			// 	})
				
			// 	// // --- 演示用假数据 (请删除这部分，使用上面的 request) ---
			// 	// let demoData = [];
			// 	// for(let i=0; i<60; i++) {
			// 	// 	demoData.push({
			// 	// 		word: `word_${i+1}`,
			// 	// 		phonetic: `/wɜːd_${i+1}/`,
			// 	// 		meaning: `这是第 ${i+1} 个单词的中文意思测试`
			// 	// 	})
			// 	// }
			// 	// this.initData(demoData);
			// 	// // --------------------------------------------------
			// },
			// 初始化数据逻辑
			initData(data) {
				this.allWords = data;
				this.totalWords = data.length;
				this.totalPages = Math.ceil(this.totalWords / this.pageSize);
				
				// --- 新增：读取本地存储的页码 ---
				let savedPage = uni.getStorageSync('kaoyan_last_page');
				
				// 容错处理：如果保存的页码不存在，或超出总页数，或小于 1
				if (!savedPage || savedPage > this.totalPages || savedPage < 1) {
					this.currentPage = 1;
				} else {
					this.currentPage = savedPage;
				}
				// ---------------------------
				
				this.updateCurrentList();
			},
			
			// 更新当前页显示的数据
			updateCurrentList() {
				const start = (this.currentPage - 1) * this.pageSize;
				const end = start + this.pageSize;
				this.currentList = this.allWords.slice(start, end);
				
				// 滚动到顶部
				// #ifdef H5
				window.scrollTo(0, 0);
				// #endif
				// #ifdef APP-PLUS
				// APP 端可能需要特定插件或简单处理，这里暂略
				// #endif
			},
			
			// 翻页
			nextPage() {
				if (this.currentPage < this.totalPages) {
					this.currentPage++;
					this.updateCurrentList();
					// --- 新增：保存进度 ---
					uni.setStorageSync('kaoyan_last_page', this.currentPage);
					// -------------------
				}
			},
			prevPage() {
				if (this.currentPage > 1) {
					this.currentPage--;
					this.updateCurrentList();
					// --- 新增：保存进度 ---
					uni.setStorageSync('kaoyan_last_page', this.currentPage);
					// -------------------
				}
			},
			
			// 2. 播放声音 (核心功能)
			playSound(word) {
				// 显示加载提示，防止用户以为没反应
				// uni.showLoading({ title: '发音中...', mask: true }); 
				
				// 使用有道词典接口 (type=1 为美音，type=0 为英音)
				// 注意：必须使用 encodeURIComponent 处理单词，防止特殊字符报错
				const audioUrl = `https://dict.youdao.com/dictvoice?audio=${encodeURIComponent(word)}&type=0`;
				
				const innerAudioContext = uni.createInnerAudioContext();
				innerAudioContext.src = audioUrl;
				// 自动播放
				innerAudioContext.play();
				
				// 播放结束回调
				innerAudioContext.onEnded(() => {
					// uni.hideLoading();
					console.log('播放完成');
				});
				
				// 错误处理
				innerAudioContext.onError((res) => {
					// uni.hideLoading();
					uni.showToast({ 
						title: '发音失败，请检查网络', 
						icon: 'none',
						duration: 2000
					});
					console.error('播放错误', res);
				});
			},
			// 重置进度方法
			resetProgress() {
				uni.showModal({
					title: '提示',
					content: '确定要将进度重置到第 1 页吗？',
					success: (res) => {
						if (res.confirm) {
							this.currentPage = 1;
							this.updateCurrentList();
							// 清除本地存储，或设为 1
							uni.setStorageSync('kaoyan_last_page', 1);
							uni.showToast({ title: '已重置', icon: 'success' });
						}
					}
				});
			}
			
		}
	}
</script>

<style>
	/* 全局容器 */
	.container {
		display: flex;
		flex-direction: column;
		height: 100vh;
		background-color: #f5f5f5;
	}

	/* 顶部 */
	.header {
		padding: 15px;
		background-color: #ffffff;
		border-bottom: 1px solid #ddd;
		display: flex;
		justify-content: space-between;
		font-size: 14px;
		color: #666;
	}
	.total-count {
		color: #007aff;
		font-weight: bold;
	}

	/* 列表滚动区域 */
	.word-list {
		flex: 1; /* 占据剩余空间 */
		overflow: hidden;
	}

	/* 单个单词行 (Flex 布局实现三列) */
	.word-item {
		display: flex;
		background-color: #fff;
		border-bottom: 1px solid #eee;
		padding: 10px 5px;
		align-items: center;
	}

	/* 第一列：单词 (占 25%) */
	.col-word {
		flex: 1; 
		text-align: left;
		padding-left: 10px;
	}
	.word-text {
		font-size: 18px;
		font-weight: bold;
		color: #333;
	}

	/* 第二列：发音 (占 25%) */
	.col-sound {
		flex: 1;
		text-align: center;
		display: flex;
		flex-direction: column;
		align-items: center;
	}
	.sound-icon {
		font-size: 20px;
		margin-bottom: 2px;
	}
	.phonetic-text {
		font-size: 12px;
		color: #888;
	}

	/* 第三列：中文意思 (占 50%) */
	.col-meaning {
		flex: 2; 
		text-align: left;
		padding-right: 10px;
	}
	.meaning-text {
		font-size: 14px;
		color: #555;
		line-height: 1.4;
	}

	/* 底部按钮 */
	.footer {
		display: flex;
		justify-content: space-around;
		padding: 10px;
		background-color: #fff;
		border-top: 1px solid #ddd;
	}
	.btn {
		width: 40%;
		font-size: 16px;
	}
	.btn-reset {
		width: 30%;
		font-size: 14px;
		background-color: #ff4d4f;
		color: white;
		margin-left: 10px;
	}
</style>