<script>
  import { onMount } from 'svelte';
  
  let people = [];
  
  // 表单状态
  let form = { id: null, firstName: "", lastName: "", age: "" };
  let isEditing = false;
  let loaded = false; // 用来检测页面是否加载成功

  // --- 核心修改：更安全的 LocalStorage 逻辑 ---
  onMount(() => {
    console.log("Component mounted!"); // 这一行会在浏览器控制台打印
    loaded = true;

    const savedData = localStorage.getItem('my-app-data');
    if (savedData) {
      try {
        // 尝试解析数据，如果数据坏了（比如不是 JSON），catch 会捕获，不会让页面变白
        people = JSON.parse(savedData);
      } catch (e) {
        console.error("数据解析失败，重置为空", e);
        localStorage.removeItem('my-app-data'); // 清除坏数据
        people = [];
      }
    }
  });

  // 监听变化自动保存
  $: {
    if (typeof window !== 'undefined' && loaded) {
      localStorage.setItem('my-app-data', JSON.stringify(people));
    }
  }

  // --- 增删改查逻辑 ---
  function handleSubmit() {
    if (isEditing) {
      const index = people.findIndex(p => p.id === form.id);
      if (index !== -1) {
        people[index] = { ...form };
        isEditing = false;
      }
    } else {
      const newPerson = { ...form, id: Date.now() };
      people = [...people, newPerson];
    }
    resetForm();
  }

  function handleDelete(id) {
    if (confirm("Are you sure?")) {
      people = people.filter(p => p.id !== id);
    }
  }

  function handleEdit(person) {
    form = { ...person };
    isEditing = true;
  }

  function resetForm() {
    form = { id: null, firstName: "", lastName: "", age: "" };
    isEditing = false;
  }
</script>

<div class="max-w-4xl mx-auto p-8 font-sans">
  
  <div class="flex justify-between items-center mb-8">
    <h1 class="text-3xl font-bold text-green-700">Task 2: Local Storage</h1>
    <a href="/" class="text-gray-500 hover:text-black">&larr; Back to Home</a>
  </div>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    
    <div class="bg-green-50 p-6 rounded-lg shadow-sm border h-fit">
      <h2 class="text-xl font-semibold mb-4 text-green-800">
        {isEditing ? 'Edit Record' : 'Add Record'}
      </h2>
      
      <form on:submit|preventDefault={handleSubmit} class="space-y-4">
        <label class="block">
          <span class="text-sm font-medium text-gray-700">First Name</span>
          <input type="text" bind:value={form.firstName} required class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"/>
        </label>
        
        <label class="block">
          <span class="text-sm font-medium text-gray-700">Last Name</span>
          <input type="text" bind:value={form.lastName} required class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"/>
        </label>

        <label class="block">
          <span class="text-sm font-medium text-gray-700">Age</span>
          <input type="number" bind:value={form.age} required class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"/>
        </label>

        <div class="flex gap-2 pt-2">
          <button type="submit" class="flex-1 bg-green-600 text-white py-2 rounded hover:bg-green-700 transition">
            {isEditing ? 'Save' : 'Add'}
          </button>
          {#if isEditing}
            <button type="button" on:click={resetForm} class="bg-gray-400 text-white px-4 rounded">Cancel</button>
          {/if}
        </div>
      </form>
    </div>

    <div class="md:col-span-2">
      <div class="overflow-x-auto bg-white rounded-lg shadow border">
        <table class="min-w-full divide-y divide-gray-200">
          <thead class="bg-gray-100">
            <tr>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">First Name</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Last Name</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Age</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200">
            {#each people as person (person.id)}
              <tr>
                <td class="px-6 py-4 font-medium">{person.firstName}</td>
                <td class="px-6 py-4 font-medium">{person.lastName}</td>
                <td class="px-6 py-4 text-gray-500">{person.age}</td>
                <td class="px-6 py-4 flex gap-2">
                  <button on:click={() => handleEdit(person)} class="text-green-600 font-bold hover:underline">Edit</button>
                  <button on:click={() => handleDelete(person.id)} class="text-red-600 font-bold hover:underline">Delete</button>
                </td>
              </tr>
            {/each}
            {#if people.length === 0}
              <tr>
                <td colspan="4" class="px-6 py-8 text-center text-gray-400">No data yet. (Using LocalStorage)</td>
              </tr>
            {/if}
          </tbody>
        </table>
      </div>
    </div>
  </div>
</div>