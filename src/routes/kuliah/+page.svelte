<script>
    import { onMount } from 'svelte';

    const API_BASE_URL = 'http://localhost:3000/api';
    let kuliah = [];
    let mahasiswa = [];
    let dosen = [];
    let matakuliah = [];

    let showModal = false;
    let isEditMode = false;
    let formData = { NIM: '', NIP: '', KodeMatkul: '', Nilai: '' };
    let modalTitle = '';

    async function fetchData() {
        const [kuliahRes, mhsRes, dosenRes, matakuliahRes] = await Promise.all([
            fetch(`${API_BASE_URL}/kuliah`),
            fetch(`${API_BASE_URL}/mahasiswa`),
            fetch(`${API_BASE_URL}/dosen`),
            fetch(`${API_BASE_URL}/matakuliah`),
        ]);
        kuliah = await kuliahRes.json();
        mahasiswa = await mhsRes.json();
        dosen = await dosenRes.json();
        matakuliah = await matakuliahRes.json();
    }

    onMount(fetchData);

    function getNamaByNIM(nim) {
        const mhs = mahasiswa.find(m => m.NIM === nim);
        return mhs ? mhs.Nama : 'N/A';
    }
    function getNamaByNIP(nip) {
        const dos = dosen.find(d => d.NIP === nip);
        return dos ? dos.Nama : 'N/A';
    }
    function getMatkulByKode(kode) {
        const mk = matakuliah.find(m => m.KodeMatkul === kode);
        return mk ? mk.NamaMatkul : 'N/A';
    }

    function openModal(mode, data = null) {
        isEditMode = mode === 'edit';
        if (isEditMode) {
            modalTitle = 'Edit Data Kuliah';
            formData = { ...data };
        } else {
            modalTitle = 'Tambah Data Kuliah Baru';
            formData = { NIM: '', NIP: '', KodeMatkul: '', Nilai: '' };
        }
        showModal = true;
    }

    async function saveData() {
        const url = isEditMode ? `${API_BASE_URL}/kuliah/${formData.id}` : `${API_BASE_URL}/kuliah`;
        const method = isEditMode ? 'PUT' : 'POST';
        
        await fetch(url, {
            method,
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(formData)
        });
        
        showModal = false;
        fetchData(); // Refetch all data to be safe
    }

    async function deleteData(id) {
        if (confirm('Apakah Anda yakin ingin menghapus data ini?')) {
            await fetch(`${API_BASE_URL}/kuliah/${id}`, { method: 'DELETE' });
            fetchData();
        }
    }
</script>

<h1 class="text-3xl font-bold text-gray-700 mb-6">Manajemen Perkuliahan</h1>
<button on:click={() => openModal('create')} class="mb-4 bg-yellow-600 text-white px-4 py-2 rounded-md shadow hover:bg-yellow-700 transition">
    Tambah Data Kuliah
</button>

<!-- Tabel Kuliah -->
<div class="bg-white shadow rounded-lg overflow-x-auto">
    <table class="min-w-full divide-y divide-gray-200">
        <thead class="bg-gray-50">
            <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Mahasiswa</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Mata Kuliah</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Dosen</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase">Nilai</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase">Aksi</th>
            </tr>
        </thead>
        <tbody class="bg-white divide-y divide-gray-200">
            {#each kuliah as k (k.id)}
            <tr>
                <td class="px-6 py-4">{getNamaByNIM(k.NIM)}</td>
                <td class="px-6 py-4">{getMatkulByKode(k.KodeMatkul)}</td>
                <td class="px-6 py-4">{getNamaByNIP(k.NIP)}</td>
                <td class="px-6 py-4">{k.Nilai}</td>
                <td class="px-6 py-4 text-right">
                    <button on:click={() => openModal('edit', k)} class="text-indigo-600 hover:text-indigo-900 mr-4">Edit</button>
                    <button on:click={() => deleteData(k.id)} class="text-red-600 hover:text-red-900">Hapus</button>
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
                            <label class="block text-sm font-medium">Mahasiswa</label>
                            <select bind:value={formData.NIM} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                                {#each mahasiswa as mhs}
                                <option value={mhs.NIM}>{mhs.Nama} ({mhs.NIM})</option>
                                {/each}
                            </select>
                        </div>
                         <div>
                            <label class="block text-sm font-medium">Mata Kuliah</label>
                            <select bind:value={formData.KodeMatkul} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                                {#each matakuliah as mk}
                                <option value={mk.KodeMatkul}>{mk.NamaMatkul}</option>
                                {/each}
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Dosen</label>
                            <select bind:value={formData.NIP} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                                {#each dosen as dos}
                                <option value={dos.NIP}>{dos.Nama}</option>
                                {/each}
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium">Nilai</label>
                            <input type="text" bind:value={formData.Nilai} class="mt-1 block w-full rounded-md border-gray-300 shadow-sm">
                        </div>
                    </div>
                </div>
                <div class="bg-gray-50 px-4 py-3 sm:px-6 sm:flex sm:flex-row-reverse">
                    <button type="submit" class="w-full inline-flex justify-center rounded-md border shadow-sm px-4 py-2 bg-yellow-600 text-white hover:bg-yellow-700 sm:ml-3 sm:w-auto">Simpan</button>
                    <button type="button" on:click={() => showModal = false} class="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-gray-700 hover:bg-gray-50 sm:mt-0 sm:w-auto">Batal</button>
                </div>
            </form>
        </div>
    </div>
</div>
{/if}
