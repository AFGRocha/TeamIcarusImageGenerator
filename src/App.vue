<template>
  <img class="team-icarus" src="./assets/Icarus1.png" />
  <el-tabs v-model="activeTab" class="demo-tabs" >
    <el-tab-pane label="Top 3" name="top3" />
    <el-tab-pane label="Weekly Schedule" name="weekly-schedule" />
    <el-tab-pane label="Invicta Fighters Banner" name="invicta-fighters-banner" />
  </el-tabs>  
  <div v-show="activeTab === 'top3'">
    <Top3 @generate="handleGenerateTop3"/>
  </div>
  <div v-show="activeTab === 'weekly-schedule'">
    <WeeklySchedule @generate="handleGenerateWeeklySchedule"/>
  </div>
    <div v-show="activeTab === 'invicta-fighters-banner'">
    <InvictaFightersBanner @generate="handleGenerateInvictaFightersBanner"/>
  </div>
  <Canvas ref="canvas" />

  <!-- Isto é bem parvo-->
  <div class="boldfont_loader">
    The Bold Font Loader
  </div>
  <div class="bebasneue_loader">
    Bebas Neue Loader
  </div>
  <div class="gobold_loader">
    Gobold Bold Loader
  </div>
</template>

<script>
import Top3 from "./components/Top3.vue";
import Canvas from "./components/Canvas.vue"
import WeeklySchedule from './components/WeeklySchedule.vue';
import InvictaFightersBanner from './components/InvictaFightersBanner.vue';

export default {
  name: "App",
  components: {
    Top3,
    Canvas, 
    WeeklySchedule,
    InvictaFightersBanner
  },
  data() {
    return {
      activeTab: "top3",
    };
  },
  methods: {
    handleGenerateTop3(form) {
      this.$refs.canvas.generateTop3(form);
    },
    handleGenerateThumbnail(form) {
      this.$refs.canvas.generateThumbnail(form);
    },
    handleGenerateWeeklySchedule(form) {
      this.$refs.canvas.generateWeeklySchedule(form);
    },
    handleGenerateInvictaFightersBanner(form) {
      this.$refs.canvas.generateInvictaFightersBanner(form);
    },
  },
};
</script>

<style>
body {
  background-color: #202124;
}
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: white;
}

.el-tabs__item {
  color: white;
}

.el-form-item__label {
  color: white !important;
}

.team-icarus {
  width: 70px;
  float: right;
}

@import url('https://fonts.cdnfonts.com/css/the-bold-font');

@font-face {
  font-family: 'Gobold Bold';
  src: url('./assets/Gobold Bold.otf') format('opentype');
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&display=swap');

.boldfont_loader {
  opacity: 0;
  font-family: 'The Bold Font';
}
.bebasneue_loader {
  opacity: 0;
  font-family: 'Bebas Neue';
}
.gobold_loader {
  opacity: 0;
  font-family: 'Gobold Bold';
}
</style>
