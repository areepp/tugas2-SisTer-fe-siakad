<script>
    import { onMount } from 'svelte';

    const API_URL = 'http://localhost:3000/api/matakuliah';
    let matakuliah = [];
    let showModal = false;
    let isEditMode = false;
    let formData = { KodeMatkul: '', NamaMatkul: '', SKS: 0, Semester: 0 };
    let modalTitle = '';

    async function fetchMatakuliah() {
        const response = await fetch(API_URL);
        matakuliah = await response.json();
    }

    onMount(fetchMatakuliah);

    function openModal(mode, data = null) {
        isEditMode = mode === 'edit';
        if (isEditMode) {
            modalTitle = 'Edit Data Mata Kuliah';
            formData = { ...data };
        } else {
            modalTitle = 'Tambah Mata Kuliah Baru';
            formData = { KodeMatkul: '', NamaMatkul: '', SKS: 0, Semester: 0 };
        }
        showModal = true;
    }

    async function saveData() {
        const url = isEditMode ? `${API_URL}/${formData.KodeMatkul}` : API_URL;
        const method = isEditMode ? 'PUT' : 'POST';
        
        await fetch(url, {
            method,
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(formData)
        });
        
        showModal = false;
        fetchMatakuliah();
    }

    async function deleteData(kode) {
        if (confirm('Apakah Anda yakin ingin menghapus data ini?')) {
            await fetch(`${API_URL}/${kode}`, { method: 'DELETE' });
            fetchMatakuliah();
        }
    }
</script>

<h1 class="text-3xl font-bold text-gray-700 mb-6">Manajemen Mata Kuliah</h1>
<button on:click={() => openModal('create')} class="mb-4 bg-green-600 text-white px-4 py-2 rounded-md shadow hover:bg-green-700 transition">
    Tambah Mata Kuliah
</button>

<!-- Tabel Matakuliah -->
<div class="bg-white shadow rounded-lg overflow-x-auto">
    <table class="min-w-full divide-y divide-gray-200">
        <thead class="bg-gray-50">
            <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Kode</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Nama Mata Kuliah</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">SKS</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Semester</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">Aksi</th>
            </tr>
        </thead>
        <tbody class="bg-white divide-y divide-gray-200">
            {#each matakuliah as mk (mk.KodeMatkul)}
            <tr>
                <td class="px-6 py-4">{mk.KodeMatkul}</td>
                <td class="px-6 py-4">{mk.NamaMatkul}</td>
                <td class="px-6 py-4">{mk.SKS}</td>
                <td class="px-6 py-4">{mk.Semester}</td>
                <td class="px-6 py-4 text-right">
                    <button on:click={() => openModal('edit', mk)} class="text-indigo-600 hover:text-indigo-900 mr-4">Edit</button>
                    <button on:click={() => deleteData(mk.KodeMatkul)} class="text-red-600 hover:text-red-900">Hapus</button>
                </td>
            </tr>
            {/each}
        </tbody>
    </table>
</div>

<!-- Modal -->
{#if showModal}
<div class="fixed z-10 inset-0 overflow-y-auto">
    <div class="flex items-center justify-center min-h-screen">
        <div on:click={() => showModal = false} class="fixed inset-0 bg-black/50"></div>
        <div class="bg-white rounded-lg text-left overflow-hidden shadow-xl transform sm:max-w-lg sm:w-full z-50">
            <form on:submit|preventDefault={saveData}>
                <div class="bg-white px-4 pt-5 pb-4 sm:p-6">
                    <h3 class="text-lg font-medium text-gray-900">{modalTitle}</h3>
                    <div class="mt-4 space-y-4">
                         <div>
                            <label class="block text-sm font-medium">Kode Matkul</label>
                            <input type="text" bind:value={formData.KodeMatkul} disabled={isEditMode} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm disabled:bg-gray-100">
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Nama Matkul</label>
                            <input type="text" bind:value={formData.NamaMatkul} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                        <div>
                            <label class="block text-sm font-medium">SKS</label>
                            <input type="number" bind:value={formData.SKS} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Semester</label>
                            <input type="number" bind:value={formData.Semester} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                    </div>
                </div>
                <div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
                    <button type="submit" class="w-full inline-flex justify-center rounded-md border shadow-sm px-4 py-2 bg-green-600 text-white hover:bg-green-700 sm:ml-3 sm:w-auto">Simpan</button>
                    <button type="button" on:click={() => showModal = false} class="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-gray-700 hover:bg-gray-50 sm:mt-0 sm:w-auto">Batal</button>
                </div>
            </form>
        </div>
    </div>
</div>
{/if}
