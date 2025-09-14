<script>
    import { onMount } from 'svelte';

    const API_URL = 'http://localhost:3000/api/mahasiswa';
    let mahasiswa = [];
    let showModal = false;
    let isEditMode = false;
    let formData = { NIM: '', Nama: '', Alamat: '' };
    let modalTitle = '';

    async function fetchMahasiswa() {
        const response = await fetch(API_URL);
        mahasiswa = await response.json();
    }

    onMount(fetchMahasiswa);

    function openModal(mode, data = null) {
        isEditMode = mode === 'edit';
        if (isEditMode) {
            modalTitle = 'Edit Data Mahasiswa';
            formData = { ...data };
        } else {
            modalTitle = 'Tambah Mahasiswa Baru';
            formData = { NIM: '', Nama: '', Alamat: '' };
        }
        showModal = true;
    }

    async function saveData() {
        const url = isEditMode ? `${API_URL}/${formData.NIM}` : API_URL;
        const method = isEditMode ? 'PUT' : 'POST';
        
        await fetch(url, {
            method,
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(formData)
        });
        
        showModal = false;
        fetchMahasiswa();
    }

    async function deleteData(nim) {
        if (confirm('Apakah Anda yakin ingin menghapus data ini?')) {
            await fetch(`${API_URL}/${nim}`, { method: 'DELETE' });
            fetchMahasiswa();
        }
    }
</script>

<h1 class="text-3xl font-bold text-gray-700 mb-6">Manajemen Mahasiswa</h1>
<button on:click={() => openModal('create')} class="mb-4 bg-indigo-600 text-white px-4 py-2 rounded-md shadow hover:bg-indigo-700 transition">
    Tambah Mahasiswa
</button>

<!-- Tabel Mahasiswa -->
<div class="bg-white shadow rounded-lg overflow-x-auto">
    <table class="min-w-full divide-y divide-gray-200">
        <thead class="bg-gray-50">
            <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">NIM</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Nama</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Alamat</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">Aksi</th>
            </tr>
        </thead>
        <tbody class="bg-white divide-y divide-gray-200">
            {#each mahasiswa as mhs (mhs.NIM)}
            <tr>
                <td class="px-6 py-4">{mhs.NIM}</td>
                <td class="px-6 py-4">{mhs.Nama}</td>
                <td class="px-6 py-4">{mhs.Alamat}</td>
                <td class="px-6 py-4 text-right">
                    <button on:click={() => openModal('edit', mhs)} class="text-indigo-600 hover:text-indigo-900 mr-4">Edit</button>
                    <button on:click={() => deleteData(mhs.NIM)} class="text-red-600 hover:text-red-900">Hapus</button>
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
                            <label class="block text-sm font-medium">NIM</label>
                            <input type="text" bind:value={formData.NIM} disabled={isEditMode} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm disabled:bg-gray-100">
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Nama</label>
                            <input type="text" bind:value={formData.Nama} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Alamat</label>
                            <input type="text" bind:value={formData.Alamat} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                    </div>
                </div>
                <div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
                    <button type="submit" class="w-full inline-flex justify-center rounded-md border shadow-sm px-4 py-2 bg-indigo-600 text-white hover:bg-indigo-700 sm:ml-3 sm:w-auto">Simpan</button>
                    <button type="button" on:click={() => showModal = false} class="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-gray-700 hover:bg-gray-50 sm:mt-0 sm:w-auto">Batal</button>
                </div>
            </form>
        </div>
    </div>
</div>
{/if}
