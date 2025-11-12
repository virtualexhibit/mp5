<template>
  <div class="mapty-app">
    <!-- SIDEBAR -->
    <div class="sidebar">
      <img src="logo.png" alt="Logo" class="logo" />

      <!-- Remove all button -->
      <CommonButtons
        v-if="showRemoveAll"
        :item="{ buttons: [recipe.buttons.buttons.find(b => b.text === 'Remove all')] }"
        @resetAll="reset"
      />

      <!-- Workout form -->
      <form class="form" :class="{ hidden: !formVisible }" @submit.prevent="_newWorkout" @keydown.enter.prevent>
        <div v-for="field in visibleFields" :key="field.key" class="form__row">
          <label v-if="field.label" class="form__label">{{ field.label }}</label>

          <select
            v-if="field.component === 'select'"
            v-bind="field.directives"
            v-model="formData.type"
            class="form__input"
            @change="_toggleElevationField"
          >
            <option v-for="opt in field.options" :key="opt.value" :value="opt.value">
              {{ opt.label }}
            </option>
          </select>

          <TextInput
            v-else-if="field.component === 'TextInput'"
            :item="field"
            v-model="formData[field.key]"
          />
        </div>

        <CommonButtons
          :item="{ buttons: [recipe.buttons.buttons.find(b => b.text === 'OK')] }"
          @submitForm="_newWorkout"
        />
      </form>

      <!-- Workouts List -->
      <ul class="workouts">
        <li
          v-for="workout in workouts"
          :key="workout.id"
          :class="['workout', `workout--${workout.type}`]"
          @click="_moveToPopup(workout)"
        >
          <div class="workout__header">
            <h2 class="workout__title">{{ workout.description }}</h2>
            <div class="workout__actions">
              <button @click.stop="_deleteWorkout(workout)" class="icon-btn" title="Delete Workout">🗑️</button>
            </div>
          </div>

          <div class="workout__details">
<!-- 1 -->
            <template
  v-for="field in filteredWorkoutFields"
  :key="field.key"
>
  <span class="workout__icon">
    {{ field.icon.includes('/') ? (workout.type === 'running' ? '🏃' : '🚴') : field.icon }}
  </span>
  <span class="workout__value">{{ workout[field.key] }}</span>
  <span class="workout__unit">{{ field.unit }}</span>
</template>

          </div>
        </li>
      </ul>

      <p class="copyright">
        &copy; Copyright by
        <a class="twitter-link" target="_blank" href="https://twitter.com/jonasschmedtman">
          Jonas Schmedtmann
        </a>. Use for learning or your portfolio.
      </p>
    </div>

    <!-- MAP -->
    <div id="map"></div>
  </div>
</template>

<script>
import L from "leaflet";
import "leaflet/dist/leaflet.css";
import { MAPTY_FORM_RECIPE, WORKOUT_RECIPE } from "./Recipes/rMaptyApp.js";
import CommonButtons from "./SubComponents/CommonButtons.vue";
import TextInput from "./SubComponents/TextInput.vue";
import { Running, Cycling } from './Recipes/workout.js';

export default {
  name: "MaptyApp",
  components: { CommonButtons, TextInput },
  data() {
    return {
      recipe: MAPTY_FORM_RECIPE,
      workoutRecipe: WORKOUT_RECIPE,
      formData: {
        type: "running",
        distance: "",
        duration: "",
        cadence: "",
        elevation: "",
      },
      workouts: [],
      map: null,
      mapZoomLevel: 13,
      mapEvent: null,
      formVisible: false,
    };
  },
  mounted() {
    // 3
    this._getLocalStorage();
    this._getPosition();

  },
  computed: {
    visibleFields() {
      return this.recipe.fields.filter((field) => {
        if (field.key === "cadence") return this.formData.type === "running";
        if (field.key === "elevation") return this.formData.type === "cycling";
        return true;
      });
    },
    //1
    filteredWorkoutFields() {
      return this.workoutRecipe.workoutFields.filter((field) => {
        if (!field.type) return true; 
        if (field.type === this.formData.type) return true; 
        return false; 
      });
    },

   
    showRemoveAll() {
      return this.workouts.length > 0;
    },
  },
methods: {
  _getPosition() {
    if (navigator.geolocation) {
      navigator.geolocation.getCurrentPosition(
        this._loadMap,
        () => alert("Could not get your position!")
      );
    }
  },
// 4
_loadMap(position) {
  const { latitude, longitude } = position.coords;
  this.map = L.map("map").setView([latitude, longitude], this.mapZoomLevel);

  L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
    attribution:
      '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  }).addTo(this.map);

  this.map.on("click", this._showForm);

  // Render markers from localStorage now that the map exists
  this.workouts.forEach((workout) => this._renderWorkoutMarker(workout));
},

  _showForm(mapE) {
    this.mapEvent = mapE;
    this.formVisible = true;
    this.$nextTick(() => {
      const distanceInput = this.$el.querySelector(".form__input--distance");
      if (distanceInput) distanceInput.focus();
    });
  },

  _hideForm() {
    Object.keys(this.formData).forEach((key) => {
      this.formData[key] = key === "type" ? "running" : "";
    });
    this.formVisible = false;
  },

  _toggleElevationField() {},

  _newWorkout() {
    const validInput = (...inputs) => inputs.every((inp) => Number.isFinite(inp));
    const allPositive = (...inputs) => inputs.every((inp) => inp > 0);

    const { type, distance: dist, duration: dur, cadence, elevation } = this.formData;
    const distance = +dist;
    const duration = +dur;
    const { lat, lng } = this.mapEvent.latlng;

    let workout;

    if (type === "running") {
      const cad = +cadence;
      if (!validInput(distance, duration, cad) || !allPositive(distance, duration, cad))
        return alert("Inputs must be positive numbers!");
      workout = new Running([lat, lng], distance, duration, cad);
    }

    if (type === "cycling") {
      const elev = +elevation;
      if (!validInput(distance, duration, elev) || !allPositive(distance, duration))
        return alert("Inputs must be positive numbers!");
      workout = new Cycling([lat, lng], distance, duration, elev);
    }

    this.workouts.unshift(workout);
    this._renderWorkoutMarker(workout);
    this._hideForm();
// 3
      this._setLocalStorage();

  },

  _renderWorkoutMarker(workout) {
    // 2
    workout.marker = L.marker(workout.coords)
      .addTo(this.map)
      .bindPopup(
        L.popup({
          maxWidth: 250,
          minWidth: 100,
          autoClose: false,
          closeOnClick: false,
          className: `${workout.type}-popup`,
        })
      )
      .setPopupContent(`${workout.type === "running" ? "🏃" : "🚴"} ${workout.description}`)
      .openPopup();
  },

  _moveToPopup(workout) {
    if (!this.map || !workout.marker) return;
    this.map.setView(workout.coords, this.mapZoomLevel, {
      animate: true,
      pan: { duration: 1 },
    });
    workout.marker.openPopup();
  },

  _deleteWorkout(workout) {
    const index = this.workouts.findIndex((w) => w.id === workout.id);
    if (index === -1) return;

    if (workout.marker) this.map.removeLayer(workout.marker);
    this.workouts.splice(index, 1);
// 3
      this._setLocalStorage();

  },

  reset() {
    this.workouts.forEach((w) => {
      if (w.marker) this.map.removeLayer(w.marker);
    });
    this.workouts = [];
  },
// 3
_setLocalStorage() {
  const workoutsToStore = this.workouts.map(workout => {
    const { id, type, coords, distance, duration, cadence, elevation, description } = workout;
    return { id, type, coords, distance, duration, cadence, elevation, description };
  });
  localStorage.setItem("workouts", JSON.stringify(workoutsToStore));
},
// 3
_getLocalStorage() {
  const data = JSON.parse(localStorage.getItem("workouts"));
  if (!data) return;

  this.workouts = data.map(work => {
    // Recreate proper class instances (Running / Cycling) if needed
    let workout;
    if (work.type === "running") {
      workout = new Running(work.coords, work.distance, work.duration, work.cadence);
    } else if (work.type === "cycling") {
      workout = new Cycling(work.coords, work.distance, work.duration, work.elevation);
    }
    return workout;
  });

  // Render markers on the map
  this.workouts.forEach(workout => this._renderWorkoutMarker(workout));
},
},

};
</script>


<style>
.mapty-app {
  display: flex;
  height: 100vh;
  width: 100%;
  overflow: hidden;
}

.sidebar {
  flex: 0 0 35rem;
  background-color: #2d3439;
  padding: 30px 50px 40px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

#map {
  flex: 1;
  height: 100%;
  width: 100%;
}

.logo {
  height: 5.2rem;
  align-self: center;
  margin-bottom: 4rem;
}

.workouts {
  list-style: none;
  flex: 1;
  overflow-y: auto;
  margin: 0;
  padding: 0;
}

.workout {
  background-color: #333a3f;
  margin-bottom: 1rem;
  padding: 1rem 1.5rem;
  border-radius: 10px;
  border-left: 0.5rem solid transparent;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

li.workout--running { border-left-color: #ffb545; }
li.workout--cycling { border-left-color: #00c46a; }

.workout__title { font-size: 1.4rem; font-weight: 600; margin-bottom: 0.5rem; color: #ececec; }
.workout__details { display: flex; align-items: center; gap: 1rem; color: #fff; flex-wrap: nowrap; justify-content: flex-start; }
.workout__details span { display: flex; align-items: center; gap: 0.25rem; min-width: 0; }
.workout__value { font-weight: 500; font-size: 1.1rem; }
.workout__unit { font-size: 0.9rem; opacity: 0.8; }
.workout__header { display: flex; justify-content: space-between; align-items: center; }
.workout__actions { display: flex; gap: 0.5rem; }

.icon-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
  color: #fff;
  padding: 0;
  transition: 0.2s;
}
.icon-btn:hover { transform: scale(1.2); }

.form {
  background-color: #42484d;
  border-radius: 10px;
  padding: 2rem;
  margin-bottom: 2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.2rem 2rem;
  width: 100%;
  transition: all 0.3s ease;
  box-shadow: 0 4px 8px rgba(0,0,0,0.25);
}
.form__row { display: flex; flex-direction: column; }
.form__label { color: #ececec; font-size: 1.2rem; font-weight: 500; margin-bottom: 0.4rem; text-transform: capitalize; letter-spacing: 0.3px; }
.form__input {
  width: 100%;
  font: inherit;
  font-size: 1.35rem;
  padding: 0.7rem 1rem;
  border-radius: 8px;
  border: 1px solid transparent;
  background-color: #2d3439;
  color: #ececec;
  outline: none;
  transition: all 0.25s ease;
}
.form__input::placeholder { color: #aaa; opacity: 0.8; }
.form__input:focus { background-color: #333a3f; border: 1px solid #ffb545; box-shadow: 0 0 4px rgba(255,181,69,0.4); color: #fff; }
.form.hidden { transform: translateY(-3rem); opacity: 0; height: 0; padding: 0; margin: 0; overflow: hidden; }

select.form__input { cursor: pointer; }

.custom__btns { display: flex; justify-content: center; align-items: center; padding: 1rem; }
.custom__btn { padding: 0.5rem 1rem; font-size: 1.3rem; background-color: #c20000; color: #ececec; border: none; border-radius: 5px; }
.custom__btns.hidden { transform: translateY(-30rem); height: 0; padding: 0; margin-bottom: 0; opacity: 0; }

@media (max-width: 500px) {
  html { font-size: 48%; }
  .mapty-app { flex-direction: column-reverse; }
  .sidebar { height: 55%; flex-basis: auto; padding: 1rem; }
  .logo { margin-bottom: 1rem; }
  .workout__details { flex-wrap: wrap; gap: 0.8rem 1.2rem; }
}
</style>