<template>
  <div id="library">
    <div v-if="!games.length">您还没有游戏</div>

    <div v-else>
      <div
        class="game-item"
        v-for="(game, index) in games"
        :key="index"
      >
        <div class="header">《{{ game.name }}》</div>

        <div class="content">
          <el-col :span="6" style="text-align: center">
            <el-image
              class="cover"
              fit="contain"
              :src="game.thumb_url"
            >
              <div slot="placeholder" class="image-slot">
                加载中<span class="dot">...</span>
              </div>
            </el-image>
          </el-col>

          <el-col :span="14">
            <div class="desc">
              {{ game.name }}
            </div>

            <div class="actions">
              <el-button type="primary" size="mini">下载</el-button>
              <el-button type="success" size="mini">开始游玩</el-button>

              <!-- 💬 客服按钮（跳转版） -->
              <el-button
                type="text"
                class="service-btn"
                @click="goSupport(game)"
              >
                <i class="el-icon-service"></i> 客服
              </el-button>
            </div>
          </el-col>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// 目前先用假数据
export default {
  data() {
    return {
      games: [
        {
          id: 1,
          name: "纪元1800",
          thumb_url: "http://localhost:3000/uploads/upload_d7909ff518276ddefca28dd5941dc6af.jpg",
        },
        {
          id: 2,
          name: "文明6",
          thumb_url: "http://localhost:3000/uploads/upload_ce9903b283e660d41f91e7b9e6de3180.png",
        }
      ]
    };
  },
  methods: {
    // ⭐跳转到客服页面（替代原来的弹窗）
    goSupport(game) {
      this.$router.push(`/me/support/${game.id}`);
    }
  }
};
</script>

<style scoped>
.game-item {
  margin: 10px;
  box-shadow: 0px 0px 2px 2px #d8d8d833;
}

.header {
  padding: 15px;
  font-size: 16px;
  font-weight: bold;
}

.content {
  min-height: 150px;
  padding: 15px;
  border-bottom: 1px solid #d8d8d87d;
  display: flex;
  align-items: center;
}

.cover {
  max-width: 200px;
  height: 79px;
  border-radius: 5px;
}

.desc {
  padding-left: 20px;
  font-size: 20px;
  margin-bottom: 10px;
}

.actions {
  margin-top: 10px;
}

.service-btn {
  color: #999;
  margin-left: 10px;
  font-size: 12px;
}

.service-btn:hover {
  color: #409EFF;
}
</style>
