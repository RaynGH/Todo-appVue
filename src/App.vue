<script setup>
import { ref, computed } from 'vue';

const newTask = ref('');
const tasks = ref([]);
const filter = ref("all");

//Adds a new task to the list
function addTask() {
    const title = newTask.value.trim();
    if (!title) return;
    tasks.value.push ({ id: Date.now(), title, done: false });
    newTask.value = '';
}


//Toggles all task's done status
function toggleTask(id){
    const t = tasks.value.find(t => t.id === id);
    if (t) t.done = !t.done;
}


//Checks or unchecks all tasks
function setAll(checked){
    tasks.value.forEach(t => (t.done = checked));
}

//Clears all completed tasks 
function clearCompleted(){
    tasks.value = tasks.value.filter(t => !t.done); 
}

//Delete task with confirmation
function deleteTask(id){
    const task = tasks.value.find(t => t.id === id);
    if(!task) return;

    const prompt = confirm(`Delete Task: "${task.title}"?`);
    if(prompt){
      tasks.value = tasks.value.filter(t => t.id !== id);
    }
}

//Displays the total number of tasks, completed tasks, and active tasks

const totalCount = computed(() => tasks.value.length);
const completedCount =  computed(() => tasks.value.filter(t => t.done).length);
const activeCount = computed(() => totalCount.value - completedCount.value);
// const allDone = computed(() => totalCount.value > 0 && completedCount.value === totalCount.value);


//Filters the list of all tasks - Active / Completed / All
const filteredTasks = computed(() => {
    switch (filter.value){
      case "active":
        return tasks.value.filter(t => !t.done);
      case "completed":
        return tasks.value.filter(t => t.done);
      default:
        return tasks.value;
    }
})

</script>

<template>
  <div class="min-h-screen bg-gray-50 text-gray-900 dark:bg-gray-900 dark:text-gray-100">
        <div class="mx-auto max-w-md p-6">
          <h1 class="text-2xl font-semibold tracking-tight">TO-DO</h1>
          <form @submit.prevent="addTask" class="mt-4 flex items-center gap-2">
            <input v-model="newTask" type="text" placeholder="Enter a task" class="flex-1 rounded-lg border-gray-300 bg-white px-3 py-2 text-sm outline-none
            placeholder:text-gray-400 focus:border-indigo-500 focus:ring-indigo-500/50 dark:border-gray-700 dark:bg-gray-800 dark:placeholder:text-gray-500"/>
            <button type="submit" :disabled="!newTask || !newTask.trim()" class="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-medium text-white transition focus:outline-none
            focus:ring-2 focus:ring-indigo-500/60 hover:bg-indigo-700 active:bg-indigo-800 disabled:cursor-not-allowed disabled:opacity-50">Add</button>
          </form>

          <div v-if="totalCount > 0" class="mt-4 flex flex-wrap items-center justify-between gap-3 text-sm">
              <div class="inline-flex rounded-lg border border-gray-200 bg-white p-1">
                  <button :class="filter === 'all' ? 'bg-indigo-600 text-white' : 'text-gray-700 hover:bg-gray-50'" class="rounded-md px-3 py-1"
                    @click="filter = 'all'" :disabled="filter === 'all'">All</button>
                  <button :class="filter === 'active' ? 'bg-indigo-600 text-white' : 'text-gray-700 hover:bg-gray-50'" class="rounded-md px-3 py-1"
                    @click="filter = 'active'" :disabled="filter === 'active'">Active</button>
                  <button :class="filter === 'completed' ? 'bg-indigo-600 text-white' : 'text-gray-700 hover:bg-gray-50'" class="rounded-md px-3 py-1"
                    @click="filter = 'completed'" :disabled="filter === 'completed'">Completed</button>
              </div>
              <div class="inline-flex items-center bg-white text-gray-600 rounded-lg border-gray-200 gap-2 py-1 px-3">
                  <input type="checkbox" class="h-4 w-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500 disabled:opacity-40"
                  :checked="totalCount > 0 && completedCount === totalCount" :disabled="totalCount === 0" @change="setAll($event.target.checked)"/>
                  <span class="select-none font-bold p-1">Toggle all</span>
              </div>
            </div>

          <div class="tasks m-5">
            <p v-if="tasks.length === 0">No Task yet. Add one above</p>

            <template v-else>
              <ul class="mt-6 space-y-2">
                <li v-for="task in filteredTasks" :key="task.id" class="flex items-center justify-between rounded-lg border border-gray-200 bg-white px-3 py-2 shadow-sm hover:bg-gray-50">
                  <div class="flex items-center gap-2">
                      <input type="checkbox" :checked="task.done" @change="toggleTask(task.id)" class="h-4 w-4 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500"/>
                      <span :class="{ 'line-through text-gray-400': task.done }" class="text-sm text-gray-900">{{ task.title }}</span>
                  </div>
                  <button type="button" class="rounded px-2 py-1 text-xs font-medium text-indigo-600 transition hover:bg-indigo-50 hover:text-indigo-700 active:bg-indigo-100
                  " aria-label="Delete Task" title="Delete" @click="deleteTask(task.id)">✖</button>
                </li>
              </ul>

              <button class="rounded-md mt-5 px-3 py-1 font-medium transition disabled:cursor-not-allowed disabled:opacity-40 text-red-600 hover:bg-red-50 hover:text-red-700 active:bg-red-100"
               type="button" :disabled="completedCount === 0" @click="clearCompleted"> Clear </button>
                 <p class="text-gray-600">
                    {{ activeCount }} Active 
                </p>
                <span class="text-gray-600">{{ completedCount }}/{{ totalCount }} DONE</span>
             </template>
          
            </div>
        </div>
  </div>
</template>


