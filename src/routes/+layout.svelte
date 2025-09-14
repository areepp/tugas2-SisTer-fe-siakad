<script>
  import "../app.css";
</script>

<main>
  <nav class="bg-white shadow-md">
    <div class="container mx-auto px-6 py-3 flex justify-between items-center">
      <a href="/" class="text-xl font-bold text-gray-700">Sistem Akademik</a>
      <div class="flex space-x-4">
        <a href="/mahasiswa" class="text-gray-600 hover:text-indigo-600">Mahasiswa</a>
        <a href="/dosen" class="text-gray-600 hover:text-indigo-600">Dosen</a>
        <a href="/matakuliah" class="text-gray-600 hover:text-indigo-600">Mata Kuliah</a>
        <a href="/kuliah" class="text-gray-600 hover:text-indigo-600">Perkuliahan</a>
        <a href="/pengumuman" class="text-gray-600 hover:text-blue-500 ml-3 border-l pl-3">Pengumuman</a>
      </div>
    </div>
  </nav>

  <div class="container mx-auto p-6">
    <slot />
  </div>
</main>
