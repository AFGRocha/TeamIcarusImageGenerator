<template>
    <el-form :model="form" label-width="100px" label-position="left">
      <h2>Event 1 Information</h2>
      <div style="width: 400px">
        <el-form-item label="Event">
          <el-select v-model="form.event1" value-key="name">
            <el-option value="Smash Na Invicta" />
            <el-option value="Quebra Comandos" />
            <el-option value="Invicta Fighters" />
            <el-option value="Bujas & Braga" />
          </el-select>
        </el-form-item>
        <el-form-item label="Edition">
          <el-input type="number" v-model="form.event1edition" />
        </el-form-item>
        <el-form-item label="Date">
          <el-date-picker
            v-model="form.event1date"
            type="date"
            placeholder="Pick a date"
            format="DD/MM/YYYY"
            value-format="YYYY-MM-DD"
          />
        </el-form-item>
        <el-form-item label="Game(s)">
          <el-select
            v-model="form.event1games"
            multiple
            :multiple-limit="2"
            collapse-tags
            placeholder="Select up to 2 games"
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
      <h2>Event 2 Information</h2>
      <div style="width: 400px">
        <el-form-item label="Event">
          <el-select v-model="form.event2" value-key="name">
            <el-option value="Smash Na Invicta" />
            <el-option value="Quebra Comandos" />
            <el-option value="Invicta Fighters" />
            <el-option value="Bujas & Braga" />
          </el-select>  
        </el-form-item>
        <el-form-item label="Edition">
          <el-input type="number" v-model="form.event2edition" />
        </el-form-item>
        <el-form-item label="Date">
          <el-date-picker
            v-model="form.event2date"
            type="date"
            placeholder="Pick a date"
            format="DD/MM/YYYY"
            value-format="YYYY-MM-DD"
          />
        </el-form-item>
        <el-form-item label="Game(s)">
          <el-select
            v-model="form.event2games"
            multiple
            :multiple-limit="2"
            collapse-tags
            placeholder="Select up to 2 games"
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
    name: "WeeklySchedule",
    data() {
      return {
        form: {
          event1: "",
          event1date: "",
          event1games: [],
          event2: "",
          event2date: "",
          event2games: [],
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