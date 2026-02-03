<script>

  let people = [
    { id: 1, firstName: "John", lastName: "Doe", age: 30 },
    { id: 2, firstName: "Jane", lastName: "Smith", age: 25 }
  ];


  let form = { id: null, firstName: "", lastName: "", age: "" };
  let isEditing = false;

  function handleSubmit() {
    if (isEditing) {
     
      const index = people.findIndex(p => p.id === form.id);
      people[index] = { ...form };
      isEditing = false; 
    } else {
   
      const newPerson = { ...form, id: Date.now() };
   
      people = [...people, newPerson];
    }
    

    resetForm();
  }


  function handleDelete(id) {
    if (confirm("Are you sure you want to delete this record?")) {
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
  
  <h1 class="text-3xl font-bold mb-8 text-center text-gray-800">Task 1: CRUD (Memory)</h1>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
    
    <div class="bg-gray-50 p-6 rounded-lg shadow-sm border h-fit">
      <h2 class="text-xl font-semibold mb-4 text-blue-600">
        {isEditing ? 'Edit Person' : 'Add New Person'}
      </h2>
      
      <form on:submit|preventDefault={handleSubmit} class="space-y-4">
        <div>
          <label class="block text-sm font-medium text-gray-700">First Name</label>
          <input 
            type="text" 
            bind:value={form.firstName} 
            required 
            class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"
          />
        </div>
        
        <div>
          <label class="block text-sm font-medium text-gray-700">Last Name</label>
          <input 
            type="text" 
            bind:value={form.lastName} 
            required
            class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700">Age</label>
          <input 
            type="number" 
            bind:value={form.age} 
            required
            class="mt-1 block w-full rounded border-gray-300 shadow-sm p-2 border"
          />
        </div>

        <div class="flex gap-2 pt-2">
          <button type="submit" class="flex-1 bg-blue-600 text-white py-2 rounded hover:bg-blue-700 transition">
            {isEditing ? 'Update' : 'Create'}
          </button>
          
          {#if isEditing}
            <button type="button" on:click={resetForm} class="bg-gray-400 text-white px-4 rounded hover:bg-gray-500">
              Cancel
            </button>
          {/if}
        </div>
      </form>
    </div>

    <div class="md:col-span-2">
      <div class="overflow-x-auto bg-white rounded-lg shadow border">
        <table class="min-w-full divide-y divide-gray-200">
          <thead class="bg-gray-100">
            <tr>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">ID</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">First Name</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Last Name</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Age</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200">
            {#each people as person (person.id)}
              <tr class="hover:bg-gray-50">
                <td class="px-6 py-4 text-sm text-gray-500">{person.id}</td>
                <td class="px-6 py-4 text-sm font-medium text-gray-900">{person.firstName}</td>
                <td class="px-6 py-4 text-sm text-gray-500">{person.lastName}</td>
                <td class="px-6 py-4 text-sm text-gray-500">{person.age}</td>
                <td class="px-6 py-4 text-sm flex gap-2">
                  <button 
                    on:click={() => handleEdit(person)}
                    class="text-indigo-600 hover:text-indigo-900 font-medium">
                    Edit
                  </button>
                  <button 
                    on:click={() => handleDelete(person.id)}
                    class="text-red-600 hover:text-red-900 font-medium ml-2">
                    Delete
                  </button>
                </td>
              </tr>
            {/each}
            {#if people.length === 0}
              <tr>
                <td colspan="5" class="px-6 py-8 text-center text-gray-400">No data available. Add someone!</td>
              </tr>
            {/if}
          </tbody>
        </table>
      </div>
    </div>

  </div>
  
  <div class="mt-8 text-center">
    <a href="/local-storage" class="text-blue-500 underline">Go to Task 2: Local Storage Version &rarr;</a>
  </div>
</div>