<script>
    import { onMount } from "svelte";
    import { api } from "../lib/api.js";
    import Furigana from "../components/Furigana.svelte";
    import Pagination from "../components/Pagination.svelte";
    import Percakapan from "../components/Percakapan.svelte";
    import DetailModal from "../components/DetailModal.svelte";
    import FeatureLinks from "../components/FeatureLinks.svelte";
    import FeatureIcon from "../components/FeatureIcon.svelte";
    import { kotobaMark } from "../lib/kotoba-mark.svelte.js";

    let { onNavigate = () => {} } = $props();

    let words = $state([]);
    let allWords = $state([]);
    let lessons = $state([]);
    let detailItem = $state(null);
    let loading = $state(true);
    let error = $state("");
    let lesson = $state("1");
    let requestToken = 0;
    const cache = new Map();
    let page = $state(1);
    let view = $state("card");
    let hideKanji = $state(false);
    let hideFurigana = $state(false);
    let hideArti = $state(false);
    let hidePercakapan = $state(false);
    let search = $state("");
    let flashIndex = $state(0);
    let flipped = $state(false);

    function matchesSearch(item, query) {
        const q = query.trim().toLowerCase();
        if (!q) return true;
        return [item.kanji, item.furigana, (item.terjemahan || []).join(" ")]
            .filter(Boolean)
            .some((v) => String(v).toLowerCase().includes(q));
    }

    function toggleClass(active) {
        return `flex-1 rounded-lg px-3 py-2 text-xs font-semibold transition ${
            active
                ? "bg-steel text-cream shadow-sm"
                : "text-navy/70 hover:bg-white"
        }`;
    }

    const pageSize = 10;

    const viewOptions = [
        { id: "card", label: "Card" },
        { id: "table", label: "Table" },
        { id: "flashcard", label: "Flashcard" },
    ];

    const filtered = $derived(
        (lesson === "all"
            ? words
            : words.filter((w) => String(w.lesson) === lesson)
        ).filter((w) => matchesSearch(w, search)),
    );
    const paginate = $derived(lesson === "all");
    const totalPages = $derived(
        paginate ? Math.max(1, Math.ceil(filtered.length / pageSize)) : 1,
    );
    const currentPage = $derived(paginate ? Math.min(page, totalPages) : 1);
    const paged = $derived(
        paginate
            ? filtered.slice(
                  (currentPage - 1) * pageSize,
                  currentPage * pageSize,
              )
            : filtered,
    );
    const rangeStart = $derived((currentPage - 1) * pageSize + 1);
    const rangeEnd = $derived(
        paginate
            ? Math.min(currentPage * pageSize, filtered.length)
            : filtered.length,
    );
    const flashTotal = $derived(filtered.length);
    const flashCurrent = $derived(
        flashTotal ? filtered[Math.min(flashIndex, flashTotal - 1)] : null,
    );
    const markedItems = $derived(
        (allWords.length ? allWords : words).filter((w) =>
            kotobaMark.has(w.id),
        ),
    );

    function markButtonClass(active) {
        return `inline-flex items-center gap-1.5 rounded-lg px-2.5 py-1.5 text-xs font-semibold transition ${
            active
                ? "bg-sand text-ink shadow-sm"
                : "border border-steel/30 bg-white text-navy hover:bg-cream/60"
        }`;
    }

    function toggleMark(item) {
        kotobaMark.toggle(item.id);
    }

    function startMarkedQuiz() {
        if (!markedItems.length) return;
        kotobaMark.requestQuiz();
        onNavigate("quiz-kotoba");
    }

    function resetFlash() {
        flashIndex = 0;
        flipped = false;
    }

    async function selectLesson() {
        page = 1;
        resetFlash();
        await reload();
    }

    async function reload() {
        const token = ++requestToken;
        loading = true;
        error = "";
        try {
            const data = await fetchWords(lesson);
            if (token !== requestToken) return;
            words = data;
        } catch (e) {
            if (token === requestToken) error = e.message;
        } finally {
            if (token === requestToken) loading = false;
        }
    }

    async function fetchWords(value) {
        if (cache.has(value)) return cache.get(value);
        const data =
            ((value === "all"
                ? await api.list()
                : await api.list({ lesson: value })) || []);
        cache.set(value, data);
        return data;
    }

    function selectView(id) {
        view = id;
        if (id === "flashcard") resetFlash();
    }

    function goFlash(delta) {
        if (!flashTotal) return;
        flashIndex =
            (Math.min(flashIndex, flashTotal - 1) + delta + flashTotal) %
            flashTotal;
        flipped = false;
    }

    onMount(async () => {
        loading = true;
        error = "";
        try {
            lessons = (await api.listKotobaLessons()) || [];
            if (lesson !== "all" && !lessons.includes(lesson)) {
                lesson = lessons.length ? lessons[0] : "all";
            }
            await reload();
            try {
                allWords = await fetchWords("all");
            } catch {
                // panel kotoba ditandai tetap memakai data lesson aktif
            }
            page = 1;
        } catch (e) {
            error = e.message;
        } finally {
            loading = false;
        }
    });
</script>

<div class="mx-auto max-w-3xl">
    <div
        class="mb-5 flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between"
    >
        <div>
            <h1 class="text-xl font-bold text-ink sm:text-2xl">Daftar Kotoba</h1>
            <p class="mt-1 text-sm text-navy/60">
                Lihat daftar kosakata bahasa Jepang
            </p>
        </div>
        <FeatureLinks page="kotoba" {onNavigate} />
    </div>

    <div
        class="card mb-4 flex flex-col gap-4 p-4 sm:flex-row sm:items-end sm:p-5"
    >
        <div class="flex-1">
            <label class="label" for="lesson">Filter lesson</label>
            <select
                id="lesson"
                class="input"
                bind:value={lesson}
                onchange={selectLesson}
            >
                <option value="all">Semua lesson</option>
                {#each lessons as l}
                    <option value={l}>Lesson {l}</option>
                {/each}
            </select>
        </div>

        <div>
            <span class="label">Tampilan</span>
            <div class="flex gap-1 rounded-xl bg-navy/5 p-1">
                {#each viewOptions as v}
                    <button
                        class="flex-1 rounded-lg px-3.5 py-2 text-xs font-semibold transition sm:text-sm {view ===
                        v.id
                            ? 'bg-steel text-cream shadow-sm'
                            : 'text-navy/70 hover:bg-white'}"
                        onclick={() => selectView(v.id)}
                    >
                        {v.label}
                    </button>
                {/each}
            </div>
        </div>

        <div>
            <span class="label">Sembunyikan</span>
            <div class="flex gap-1 rounded-xl bg-navy/5 p-1">
                <button
                    type="button"
                    class={toggleClass(hideKanji)}
                    onclick={() => (hideKanji = !hideKanji)}
                    aria-pressed={hideKanji}
                >
                    Kanji
                </button>
                <button
                    type="button"
                    class={toggleClass(hideFurigana)}
                    onclick={() => (hideFurigana = !hideFurigana)}
                    aria-pressed={hideFurigana}
                >
                    Furigana
                </button>
                <button
                    type="button"
                    class={toggleClass(hideArti)}
                    onclick={() => (hideArti = !hideArti)}
                    aria-pressed={hideArti}
                >
                    Arti
                </button>
                <button
                    type="button"
                    class={toggleClass(hidePercakapan)}
                    onclick={() => (hidePercakapan = !hidePercakapan)}
                    aria-pressed={hidePercakapan}
                >
                    Contoh
                </button>
            </div>
        </div>
    </div>

    <div class="mb-4">
        <input
            class="input"
            bind:value={search}
            oninput={() => {
                page = 1;
                resetFlash();
            }}
            placeholder="Cari kotoba, furigana, atau arti..."
        />
    </div>

    {#if kotobaMark.count}
        <div class="card mb-4 border-sand/70 p-4">
            <div
                class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between"
            >
                <div>
                    <p class="text-sm font-semibold text-ink">
                        Kotoba ditandai lupa
                    </p>
                    <p class="mt-0.5 text-xs text-navy/60">
                        {markedItems.length} kotoba · tersimpan sementara di tab
                        ini
                    </p>
                </div>
                <div class="flex flex-wrap gap-2">
                    <button
                        type="button"
                        class="btn-ghost px-3 py-1.5 text-xs"
                        onclick={() => kotobaMark.clear()}
                    >
                        Hapus semua
                    </button>
                    <button
                        type="button"
                        class="btn-primary px-3 py-1.5 text-xs"
                        onclick={startMarkedQuiz}
                        disabled={!markedItems.length}
                    >
                        Latihan kotoba ditandai
                    </button>
                </div>
            </div>
            {#if markedItems.length}
                <ul class="mt-3 flex flex-wrap gap-2">
                    {#each markedItems as w (w.id)}
                        <li
                            class="flex items-center gap-2 rounded-lg border border-navy/10 bg-cream/50 px-2.5 py-1.5"
                        >
                            <span class="font-jp text-sm font-bold text-ink"
                                >{w.kanji || w.furigana}</span
                            >
                            <span class="font-jp text-[11px] text-navy/60"
                                >{w.furigana}</span
                            >
                            <span
                                class="max-w-[9rem] truncate text-[11px] text-sage"
                                >{(w.terjemahan || []).join(", ")}</span
                            >
                            <button
                                type="button"
                                class="ml-1 flex h-5 w-5 items-center justify-center rounded-full text-navy/50 transition hover:bg-navy/10 hover:text-navy"
                                aria-label="Hapus tanda {w.kanji}"
                                onclick={() => kotobaMark.remove(w.id)}
                            >
                                ×
                            </button>
                        </li>
                    {/each}
                </ul>
            {:else}
                <p class="mt-2 text-xs text-navy/50">
                    Kotoba yang ditandai tidak ditemukan pada data saat ini.
                </p>
            {/if}
        </div>
    {/if}

    {#if loading}
        <div class="card p-12 text-center text-navy/60">
            <span class="animate-pulse">Memuat data...</span>
        </div>
    {:else if error}
        <div class="card border-red-300 p-8 text-center text-red-700">
            <p class="font-semibold">{error}</p>
            <button class="btn-primary mt-4" onclick={reload}>Coba lagi</button>
        </div>
    {:else if !filtered.length}
        <div class="card p-10 text-center">
            <p class="font-semibold text-ink">
                {search.trim() ? "Tidak ada hasil" : "Tidak ada kotoba"}
            </p>
            <p class="mt-1 text-sm text-navy/60">
                {search.trim()
                    ? "Coba kata kunci lain."
                    : "Belum ada kotoba untuk lesson ini."}
            </p>
        </div>
    {:else if view === "card"}
        <ul class="space-y-2.5">
            {#each paged as w (w.id)}
                <li class="card p-3.5 sm:p-4">
                    <div class="flex items-center gap-3 sm:gap-4">
                        <div class="min-w-0 flex-1">
                            <div
                                class="flex flex-wrap items-baseline gap-x-3 gap-y-1"
                            >
                                {#if !hideKanji || !hideFurigana}
                                    <Furigana
                                        kanji={w.kanji}
                                        kana={hideFurigana ? "" : w.furigana}
                                        {hideKanji}
                                        className="font-jp text-xl font-bold text-ink"
                                    />
                                {/if}
                                {#if !hideArti}
                                    <span
                                        class="text-base font-semibold text-sage sm:text-lg"
                                        >{(w.terjemahan || []).join(", ")}</span
                                    >
                                {/if}
                            </div>
                            <div class="mt-1.5 flex flex-wrap gap-1.5">
                                <span
                                    class="rounded-md bg-navy/5 px-2 py-0.5 text-[11px] font-medium text-navy/70"
                                    >{w.buku}</span
                                >
                                <span
                                    class="rounded-md bg-sand/40 px-2 py-0.5 text-[11px] font-medium text-navy/70"
                                    >Lesson {w.lesson}</span
                                >
                            </div>
                            {#if !hidePercakapan && (w.contoh_percakapan || []).length}
                                <div
                                    class="mt-2.5 rounded-lg border border-navy/5 bg-cream/60 p-2.5"
                                >
                                    <Percakapan
                                        items={w.contoh_percakapan}
                                        compact
                                    />
                                </div>
                            {/if}
                        </div>
                    </div>
                    <div class="mt-2.5 flex flex-wrap gap-2">
                        <button
                            type="button"
                            class={markButtonClass(kotobaMark.has(w.id))}
                            aria-pressed={kotobaMark.has(w.id)}
                            onclick={() => toggleMark(w)}
                        >
                            <FeatureIcon name="mark" class="h-3.5 w-3.5" />
                            {kotobaMark.has(w.id) ? "Ditandai" : "Tandai lupa"}
                        </button>
                        <button
                            type="button"
                            class="rounded-lg bg-sage px-3 py-1.5 text-xs font-semibold text-cream shadow-sm transition hover:opacity-90"
                            onclick={() => (detailItem = w)}
                        >
                            Lihat detail
                        </button>
                    </div>
                </li>
            {/each}
        </ul>
    {:else if view === "table"}
        <div class="card overflow-hidden">
            <div class="overflow-x-auto">
                <table class="w-full min-w-[760px] text-left text-sm">
                    <thead class="bg-navy text-cream">
                        <tr>
                            {#if !hideKanji}
                                <th class="px-4 py-3 font-semibold">Kanji</th>
                            {/if}
                            {#if !hideFurigana}
                                <th class="px-4 py-3 font-semibold">
                                    Furigana
                                </th>
                            {/if}
                            {#if !hideArti}
                                <th class="px-4 py-3 font-semibold">Arti</th>
                            {/if}
                            {#if !hidePercakapan}
                                <th class="px-4 py-3 font-semibold">
                                    Contoh Percakapan
                                </th>
                            {/if}
                            <th class="px-4 py-3 font-semibold">Aksi</th>
                        </tr>
                    </thead>
                    <tbody>
                        {#each paged as w (w.id)}
                            <tr
                                class="border-t border-navy/5 odd:bg-white even:bg-cream/50"
                            >
                                {#if !hideKanji}
                                    <td
                                        class="px-4 py-3 font-jp text-lg font-bold text-ink"
                                    >
                                        {w.kanji || "—"}
                                    </td>
                                {/if}
                                {#if !hideFurigana}
                                    <td class="px-4 py-3 font-jp text-navy/80">
                                        {w.furigana}
                                    </td>
                                {/if}
                                {#if !hideArti}
                                    <td
                                        class="px-4 py-3 font-semibold text-sage"
                                    >
                                        {(w.terjemahan || []).join(", ")}
                                    </td>
                                {/if}
                                {#if !hidePercakapan}
                                    <td
                                        class="min-w-[240px] px-4 py-3 align-top"
                                    >
                                        <Percakapan
                                            items={w.contoh_percakapan}
                                            compact
                                        />
                                    </td>
                                {/if}
                                <td class="px-4 py-3 align-top">
                                    <div class="flex flex-col gap-1.5">
                                        <button
                                            type="button"
                                            class={markButtonClass(
                                                kotobaMark.has(w.id),
                                            )}
                                            aria-pressed={kotobaMark.has(w.id)}
                                            onclick={() => toggleMark(w)}
                                        >
                                            <FeatureIcon
                                                name="mark"
                                                class="h-3.5 w-3.5"
                                            />
                                            {kotobaMark.has(w.id)
                                                ? "Ditandai"
                                                : "Lupa"}
                                        </button>
                                        <button
                                            type="button"
                                            class="whitespace-nowrap rounded-lg px-2.5 py-1 text-xs font-semibold text-steel transition hover:bg-navy/5 hover:text-navy"
                                            onclick={() => (detailItem = w)}
                                        >
                                            Lihat detail
                                        </button>
                                    </div>
                                </td>
                            </tr>
                        {/each}
                    </tbody>
                </table>
            </div>
        </div>
    {:else}
        <div class="mx-auto max-w-xl">
            <div
                class="mb-2 flex items-center justify-between text-sm font-semibold text-navy/70"
            >
                <span>Kartu {flashIndex + 1} / {flashTotal}</span>
                <span class="text-xs font-normal text-navy/50"
                    >Klik kartu untuk membalik</span
                >
            </div>
            <div class="h-2 w-full overflow-hidden rounded-full bg-navy/10">
                <div
                    class="h-full rounded-full bg-steel transition-all"
                    style="width: {((flashIndex + 1) / flashTotal) * 100}%"
                ></div>
            </div>

            <div
                class="flip-card mt-4 select-none"
                role="button"
                tabindex="0"
                aria-label="Balik kartu"
                onclick={() => (flipped = !flipped)}
                onkeydown={(e) => {
                    if (e.key === "Enter" || e.key === " ") {
                        e.preventDefault();
                        flipped = !flipped;
                    }
                }}
            >
                <div
                    class="flip-card-inner h-80 sm:h-96 {flipped
                        ? 'is-flipped'
                        : ''}"
                >
                    <div
                        class="flip-face card absolute inset-0 flex flex-col items-center justify-center p-6 text-center"
                    >
                        {#if !hideKanji || !hideFurigana}
                            <Furigana
                                kanji={flashCurrent.kanji}
                                kana={hideFurigana ? "" : flashCurrent.furigana}
                                {hideKanji}
                                className="font-jp text-6xl font-bold text-ink sm:text-7xl"
                            />
                        {:else}
                            <span class="text-2xl text-navy/30">—</span>
                        {/if}
                    </div>

                    <div
                        class="flip-face flip-face-back card absolute inset-0 flex flex-col items-center justify-center overflow-y-auto p-6 text-center"
                    >
                        {#if !hideArti}
                            <p
                                class="text-2xl font-semibold text-sage sm:text-3xl"
                            >
                                {(flashCurrent.terjemahan || []).join(", ") ||
                                    "—"}
                            </p>
                        {:else}
                            <span class="text-2xl text-navy/30">—</span>
                        {/if}
                    </div>
                </div>
            </div>

            <div class="mt-4 flex items-center justify-between gap-2">
                <button
                    class="btn-ghost px-3 py-2 text-xs sm:px-4 sm:text-sm"
                    onclick={() => goFlash(-1)}
                >
                    ‹ Sebelumnya
                </button>
                <button
                    class="btn-ghost px-3 py-2 text-xs sm:px-4 sm:text-sm"
                    onclick={() => (flipped = !flipped)}
                >
                    {flipped ? "Lihat soal" : "Lihat jawaban"}
                </button>
                <button
                    class="btn-ghost px-3 py-2 text-xs sm:px-4 sm:text-sm"
                    onclick={() => goFlash(1)}
                >
                    Berikutnya ›
                </button>
            </div>

            <div class="mt-3 flex flex-wrap justify-center gap-2">
                <button
                    type="button"
                    class={markButtonClass(kotobaMark.has(flashCurrent.id))}
                    aria-pressed={kotobaMark.has(flashCurrent.id)}
                    onclick={() => toggleMark(flashCurrent)}
                >
                    <FeatureIcon name="mark" class="h-3.5 w-3.5" />
                    {kotobaMark.has(flashCurrent.id)
                        ? "Ditandai"
                        : "Tandai lupa"}
                </button>
                <button
                    type="button"
                    class="rounded-lg bg-sage px-3 py-1.5 text-xs font-semibold text-cream shadow-sm transition hover:opacity-90"
                    onclick={() => (detailItem = flashCurrent)}
                >
                    Lihat detail
                </button>
            </div>
        </div>
    {/if}

    {#if !loading && !error && filtered.length && view !== "flashcard"}
        <Pagination
            page={currentPage}
            {totalPages}
            onPageChange={(p) => (page = p)}
        />

        <p class="mt-3 text-center text-xs text-navy/50">
            Menampilkan {rangeStart}–{rangeEnd} dari {filtered.length} kotoba
        </p>
    {/if}
</div>

<DetailModal item={detailItem} onClose={() => (detailItem = null)} />
