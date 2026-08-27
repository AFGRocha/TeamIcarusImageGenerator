<template>
    <el-form :model="form" label-width="100px" label-position="left">
      <h2>Invicta Fighters Banner</h2>
      <div style="width: 400px">
        <el-form-item label="Game(s)">
          <el-select
            v-model="form.games"
            multiple
            :multiple-limit="2"
            collapse-tags
            placeholder="Select 2 games"
          >
            <el-option
              v-for="option in eventGameOptions"
              :key="option.value"
              :label="option.label"
              :value="option.value"
            />
          </el-select>
        </el-form-item>
      </div>
    </el-form>
    <div class="generate-button-section">
      <el-button type="primary" @click="onClickGenerate">Generate</el-button>
    </div>
  </template>
  
  <script>  
  export default {
    name: "InvictaFightersBanner",
    data() {
      return {
        form: {
          games: [],
        },
        eventGameOptions: [
          { label: "Smash Ultimate", value: "smash" },
          { label: "Rivals 2", value: "roa2" },
          { label: "Street Fighter 6", value: "sf6" },
          { label: "Granblue Fantasy Versus Rising", value: "gbvsr" },
          { label: "Guilty Gear Strive", value: "ggst" },
          { label: "Tekken 8", value: "tekken8" },
          { label: "Under Night In-Birth Sys:Celes", value: "uni2" },
          { label: "Marvel Tokon: Fighting Souls", value: "tokon" },
          { label: "Avatar Legends: The Fighting Game", value: "avatar" },
        ],
      };
    },
    methods: {
      onClickGenerate() {
        this.$emit("generate", this.form);
      },
    },
  };
  </script>
  
  <style scoped>
  .select-image {
    width: 100px;
  }
  .select-option {
    height: 100%;
  }
  h2 {
    text-align: left;
  }
  .player-data {
    display: flex;
  }
  
  .players {
    text-align: left;
    padding-top: 10px;
    padding-right: 50px;
    padding-left: 10px;
    border-style: solid;
  }
  
  .generate-button-section {
    float: left;
    padding-top: 30px;
  }
  </style>