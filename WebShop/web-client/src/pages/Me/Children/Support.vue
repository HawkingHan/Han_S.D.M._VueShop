<template>
  <div class="support-page">

    <!-- 左侧 游戏信息卡片 -->
    <div class="left-panel">
      <el-card shadow="hover">
        <img :src="game.thumb_url" class="cover"/>
        <h2>{{ game.name }}</h2>
        <p class="desc">{{ game.desc }}</p>
      </el-card>
    </div>

    <!-- 右侧 功能区 -->
    <div class="right-panel">
      <el-card shadow="hover" class="action-card">

        <h3>请选择您需要的帮助</h3>

        <el-button
          type="primary"
          size="medium"
          class="action-btn"
          @click="goFeedback"
        >
          反馈问题
        </el-button>

        <el-button
          type="danger"
          size="medium"
          class="action-btn"
          @click="goRefund"
        >
          申请退款
        </el-button>
      </el-card>
    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      gameId: null,
      game: {
        name: "",
        thumb_url: "",
        desc: ""
      }
    };
  },

  created() {
    this.gameId = this.$route.params.id;

    // 先用临时数据（以后可接后端）
    this.loadFakeData();
  },

  methods: {
    loadFakeData() {
      // 用传入的 ID 选择游戏（模拟）
      const all = [
        {
          id: "1",
          name: "纪元1800",
          desc: "工业革命时代的城市建设与策略模拟游戏。",
          thumb_url: "http://localhost:3000/uploads/upload_d7909ff518276ddefca28dd5941dc6af.jpg"
        },
        {
          id: "2",
          name: "文明6",
          desc: "策略游戏经典之作，打造属于你的文明。",
          thumb_url: "http://localhost:3000/uploads/upload_ce9903b283e660d41f91e7b9e6de3180.png"
        }
      ];

      this.game = all.find(g => g.id === this.gameId) || all[0];
    },

    goFeedback() {
      this.$message("（示例）跳转到问题反馈系统");
    },

    goRefund() {
      this.$message("（示例）进入退款申请流程");
    }
  }
};
</script>

<style scoped>
.support-page {
  display: flex;
  padding: 30px;
  min-height: 80vh;
  background: #f3f3f3;
}

/* 左侧游戏信息 */
.left-panel {
  width: 35%;
  padding-right: 25px;
}

.cover {
  width: 100%;
  border-radius: 8px;
  margin-bottom: 15px;
}

.desc {
  margin-top: 10px;
  color: #666;
  line-height: 22px;
}

/* 右侧操作区 */
.right-panel {
  width: 65%;
}

.action-card {
  padding: 30px;
}

.action-btn {
  width: 200px;
  margin-top: 20px;
}
</style>
