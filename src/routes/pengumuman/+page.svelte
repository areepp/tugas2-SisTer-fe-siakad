<script>
    import { onMount } from 'svelte';

    // API URL untuk service pengumuman
    const API_URL = 'http://localhost:3001/api/pengumuman';

    let pengumumanList = [];
    let showModal = false;
    let isEditMode = false;
    let currentData = {};
    let modalTitle = '';
    let isLoading = true;
    let error = null;

    // Fungsi untuk mengambil data dari API
    async function fetchData() {
        isLoading = true;
        error = null;
        try {
            const response = await fetch(API_URL);
            if (!response.ok) throw new Error('Gagal mengambil data dari server.');
            pengumumanList = await response.json();
        } catch (e) {
            error = e.message;
        } finally {
            isLoading = false;
        }
    }

    onMount(fetchData);

    // Fungsi untuk membuka modal (baik untuk membuat atau mengedit)
    function openModal(mode, data = null) {
        isEditMode = mode === 'edit';
        if (isEditMode && data) {
            modalTitle = 'Edit Pengumuman';
            currentData = { ...data };
        } else {
            modalTitle = 'Buat Pengumuman Baru';
            currentData = { judul: '', isi: '' };
        }
        showModal = true;
    }

    // Fungsi untuk menyimpan data (create/update)
    async function saveData() {
        try {
            const url = isEditMode ? `${API_URL}/${currentData.id}` : API_URL;
            const method = isEditMode ? 'PUT' : 'POST';

            const response = await fetch(url, {
                method,
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(currentData)
            });

            if (!response.ok) throw new Error('Gagal menyimpan data.');

            showModal = false;
            fetchData(); // Muat ulang data setelah berhasil
        } catch (e) {
            alert(e.message);
        }
    }

    // Fungsi untuk menghapus data
    async function deleteData(id) {
        if (confirm('Apakah Anda yakin ingin menghapus pengumuman ini?')) {
            try {
                const response = await fetch(`${API_URL}/${id}`, { method: 'DELETE' });
                if (!response.ok) throw new Error('Gagal menghapus data.');
                fetchData(); // Muat ulang data setelah berhasil
            } catch (e) {
                alert(e.message);
            }
        }
    }

    // Helper untuk format tanggal
    function formatDate(dateString) {
        const options = { year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute: '2-digit' };
        return new Date(dateString).toLocaleDateString('id-ID', options);
    }
</script>

<div class="bg-white p-6 rounded-lg shadow-md">
    <h1 class="text-3xl font-bold text-gray-700 mb-6">Manajemen Pengumuman</h1>
    <button on:click={() => openModal('create')} class="mb-4 bg-indigo-600 text-white px-4 py-2 rounded-md shadow hover:bg-indigo-700 transition">
        Buat Pengumuman Baru
    </button>

    {#if isLoading}
        <p class="text-gray-500">Memuat data...</p>
    {:else if error}
        <p class="text-red-500">Error: {error}</p>
    {:else if pengumumanList.length === 0}
        <p class="text-gray-500">Belum ada pengumuman.</p>
    {:else}
        <div class="space-y-4">
            {#each pengumumanList as item (item.id)}
                <div class="border rounded-lg p-4">
                    <h2 class="text-xl font-semibold">{item.judul}</h2>
                    <p class="text-gray-500 text-sm mb-2">Dipublikasikan pada: {formatDate(item.created_at)}</p>
                    <p class="text-gray-700 whitespace-pre-wrap">{item.isi}</p>
                    <div class="mt-4 text-right">
                        <button on:click={() => openModal('edit', item)} class="text-indigo-600 hover:text-indigo-900 mr-4">Edit</button>
                        <button on:click={() => deleteData(item.id)} class="text-red-600 hover:text-red-900">Hapus</button>
                    </div>
                </div>
            {/each}
        </div>
    {/if}
</div>

<!-- Modal untuk form Create/Update -->
{#if showModal}
<div class="fixed inset-0 bg-black/50 flex items-center justify-center p-4">
    <div class="bg-white rounded-lg shadow-xl p-6 w-full max-w-lg z-50">
        <h2 class="text-2xl font-bold mb-4">{modalTitle}</h2>
        <form on:submit|preventDefault={saveData}>
            <div class="mb-4">
                <label for="judul" class="block text-sm font-medium text-gray-700">Judul</label>
                <input type="text" id="judul" bind:value={currentData.judul} class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2" required>
            </div>
            <div class="mb-4">
                <label for="isi" class="block text-sm font-medium text-gray-700">Isi Pengumuman</label>
                <textarea id="isi" rows="6" bind:value={currentData.isi} class="mt-1 block w-full border border-gray-300 rounded-md shadow-sm p-2" required></textarea>
            </div>
            <div class="flex justify-end space-x-2">
                <button type="button" on:click={() => showModal = false} class="bg-gray-200 text-gray-800 px-4 py-2 rounded-md hover:bg-gray-300">Batal</button>
                <button type="submit" class="bg-indigo-600 text-white px-4 py-2 rounded-md hover:bg-indigo-700">Simpan</button>
            </div>
        </form>
    </div>
</div>
{/if}
