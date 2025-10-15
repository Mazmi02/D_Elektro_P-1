<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Satuan Dari Tegangan Listrik?", "id": "Volt." },
  { "en": "Apa Satuan Dari Arus Listrik?", "id": "Ampere." },
  { "en": "Apa Satuan Dari Hambatan Listrik?", "id": "Ohm." },
  { "en": "Apa Satuan Dari Daya Listrik?", "id": "Watt." },
  { "en": "Apa Simbol Untuk Tegangan Listrik?", "id": "V." },
  { "en": "Apa Simbol Untuk Arus Listrik?", "id": "I." },
  { "en": "Apa Simbol Untuk Hambatan Listrik?", "id": "R." },
  { "en": "Apa Simbol Untuk Daya Listrik?", "id": "P." },
  { "en": "Siapa Penemu Hukum Ohm?", "id": "Georg Ohm." },
  { "en": "Bagaimana Bunyi Dari Hukum Ohm?", "id": "Tegangan Lurus Dengan Arus, Hambatan." },
  { "en": "Apa Rumus Dasar Hukum Ohm?", "id": "V = I x R." },
  { "en": "Alat Apa Untuk Mengukur Tegangan Listrik?", "id": "Voltmeter." },
  { "en": "Alat Apa Untuk Mengukur Arus Listrik?", "id": "Amperemeter." },
  { "en": "Alat Apa Untuk Mengukur Hambatan Listrik?", "id": "Ohmmeter." },
  { "en": "Apa Kepanjangan Dari AC (Alternating Current)?", "id": "Arus Bolak-Balik." },
  { "en": "Apa Kepanjangan Dari DC (Direct Current)?", "id": "Arus Searah." },
  { "en": "Apa Nama Komponen Penyimpan Muatan Listrik?", "id": "Kapasitor." },
  { "en": "Apa Satuan Dari Kapasitansi Kapasitor?", "id": "Farad (F)." },
  { "en": "Apa Nama Komponen Penghambat Arus Listrik?", "id": "Resistor." },
  { "en": "Apa Fungsi Utama Dari Dioda?", "id": "Menyearahkan Arus Listrik." },
  { "en": "Apa Nama Komponen Penguat Sinyal Listrik?", "id": "Transistor." },
  { "en": "Apa Itu Rangkaian Seri?", "id": "Rangkaian Berderet." },
  { "en": "Apa Itu Rangkaian Paralel?", "id": "Rangkaian Berjajar." },
  { "en": "Bagaimana Sifat Arus Pada Rangkaian Seri?", "id": "Arus Sama Di Setiap Titik." },
  { "en": "Bagaimana Sifat Tegangan Pada Rangkaian Paralel?", "id": "Tegangan Sama Di Setiap Cabang." },
  { "en": "Apa Satuan Dari Muatan Listrik?", "id": "Coulomb (C)." },
  { "en": "Apa Satuan Dari Energi Listrik?", "id": "Joule (J)." },
  { "en": "Apa Itu Konduktor Listrik?", "id": "Bahan Penghantar Arus Listrik." },
  { "en": "Apa Itu Isolator Listrik?", "id": "Bahan Penghambat Arus Listrik." },
  { "en": "Apa Itu Semikonduktor?", "id": "Bahan Antara Konduktor Dan Isolator." },
  { "en": "Sebutkan Contoh Bahan Konduktor Listrik?", "id": "Tembaga, Emas, Perak." },
  { "en": "Sebutkan Contoh Bahan Isolator Listrik?", "id": "Karet, Plastik, Kaca." },
  { "en": "Apa Kepanjangan Dari KVL (Kirchhoff's Voltage Law)?", "id": "Hukum Tegangan Kirchhoff." },
  { "en": "Apa Kepanjangan Dari KCL (Kirchhoff's Current Law)?", "id": "Hukum Arus Kirchhoff." },
  { "en": "Apa Inti Dari Hukum KVL?", "id": "Jumlah Tegangan Rangkaian Tertutup Nol." },
  { "en": "Apa Inti Dari Hukum KCL?", "id": "Arus Masuk Sama Dengan Arus Keluar." },
  { "en": "Apa Nama Komponen Penyimpan Energi Medan Magnet?", "id": "Induktor." },
  { "en": "Apa Satuan Dari Induktansi Induktor?", "id": "Henry (H)." },
  { "en": "Apa Itu Frekuensi Dalam Listrik AC?", "id": "Jumlah Siklus Gelombang Per Detik." },
  { "en": "Apa Satuan Dari Frekuensi?", "id": "Hertz (Hz)." },
  { "en": "Berapa Frekuensi Standar Listrik Di Indonesia?", "id": "50 Hertz (Hz)." },
  { "en": "Apa Itu Transformator Atau Trafo?", "id": "Menaikkan Dan Menurunkan Tegangan AC." },
  { "en": "Apa Fungsi Dari Sekring (Fuse)?", "id": "Pengaman Terhadap Arus Berlebih." },
  { "en": "Apa Itu Grounding Dalam Sistem Listrik?", "id": "Koneksi Langsung Ke Tanah." },
  { "en": "Apa Tujuan Utama Dari Grounding?", "id": "Keamanan Dari Sengatan Listrik." },
  { "en": "Apa Itu Generator Listrik?", "id": "Mengubah Energi Mekanik Ke Listrik." },
  { "en": "Apa Itu Motor Listrik?", "id": "Mengubah Energi Listrik Ke Mekanik." },
  { "en": "Apa Satuan Dari Fluks Magnet?", "id": "Weber (Wb)." },
  { "en": "Apa Nama Lain Dari GGL (Gaya Gerak Listrik)?", "id": "Tegangan Sumber Listrik." },
  { "en": "Apa Kepanjangan Dari PCB (Printed Circuit Board)?", "id": "Papan Sirkuit Tercetak." },
  { "en": "Apa Fungsi Dari Sakelar (Switch)?", "id": "Memutus Dan Menyambung Arus Listrik." },
  { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Yang Mengalir Di Luar Jalur." },
  { "en": "Apa Yang Dimaksud Dengan Sirkuit Terpadu?", "id": "Komponen Elektronik Terintegrasi Dalam Chip." },
  { "en": "Apa Kepanjangan Dari IC (Integrated Circuit)?", "id": "Sirkuit Terpadu." },
  { "en": "Apa Fungsi Dari Baterai?", "id": "Menyimpan Energi Kimia Menjadi Listrik." },
  { "en": "Apa Itu Anoda Pada Baterai?", "id": "Kutub Positif Baterai." },
  { "en": "Apa Itu Katoda Pada Baterai?", "id": "Kutub Negatif Baterai." },
  { "en": "Apa Itu Elektrolit Dalam Baterai?", "id": "Cairan Kimia Penghantar Ion Listrik." },
  { "en": "Apa Yang Dimaksud Dengan Hubung Singkat?", "id": "Koneksi Arus Listrik Tanpa Hambatan." },
  { "en": "Apa Bahaya Dari Hubung Singkat?", "id": "Menyebabkan Kebakaran Dan Kerusakan Alat." },
  { "en": "Apa Kepanjangan Dari LED (Light Emitting Diode)?", "id": "Dioda Pemancar Cahaya." },
  { "en": "Apa Keuntungan Utama Menggunakan Lampu LED?", "id": "Hemat Energi Dan Tahan Lama." },
  { "en": "Apa Itu Osilator Dalam Elektronika?", "id": "Rangkaian Pembangkit Sinyal Periodik." },
  { "en": "Apa Fungsi Dari Relay?", "id": "Sakelar Elektromekanis." },
  { "en": "Bagaimana Cara Kerja Relay?", "id": "Medan Magnet Menggerakkan Kontak Sakelar." },
  { "en": "Apa Itu Potensiometer?", "id": "Resistor Variabel." },
  { "en": "Apa Fungsi Dari Potensiometer?", "id": "Mengatur Besaran Tegangan Atau Arus." },
  { "en": "Apa Itu Sistem Listrik Tiga Fasa?", "id": "Sistem Dengan Tiga Sumber Tegangan AC." },
  { "en": "Apa Keuntungan Sistem Listrik Tiga Fasa?", "id": "Menyalurkan Daya Lebih Besar, Stabil." },
  { "en": "Apa Yang Dimaksud Dengan Faktor Daya?", "id": "Rasio Daya Nyata Dengan Daya Semu." },
  { "en": "Berapa Nilai Ideal Faktor Daya?", "id": "Satu (1)." },
  { "en": "Apa Itu Impedansi Dalam Rangkaian AC?", "id": "Total Hambatan Pada Rangkaian AC." },
  { "en": "Apa Satuan Dari Impedansi?", "id": "Ohm (Ω)." },
  { "en": "Apa Simbol Untuk Impedansi?", "id": "Z." },
  { "en": "Apa Itu Reaktansi Kapasitif?", "id": "Hambatan Yang Timbul Dari Kapasitor." },
  { "en": "Apa Itu Reaktansi Induktif?", "id": "Hambatan Yang Timbul Dari Induktor." },
  { "en": "Apa Itu Gelombang Sinusoidal?", "id": "Bentuk Gelombang Dasar Arus Bolak-Balik." },
  { "en": "Apa Kepanjangan Dari RMS (Root Mean Square)?", "id": "Nilai Efektif Tegangan Atau Arus." },
  { "en": "Apa Itu Sensor Dalam Elektronika?", "id": "Perangkat Pendeteksi Perubahan Fisik, Kimia." },
  { "en": "Apa Fungsi Dari Multimeter?", "id": "Mengukur Tegangan, Arus, Dan Hambatan." },
  { "en": "Apa Nama Lain Untuk Multimeter?", "id": "AVO Meter." },
  { "en": "Apa Kepanjangan Dari AVO Meter?", "id": "Ampere, Volt, Ohm." },
  { "en": "Apa Itu Solder Dalam Elektronika?", "id": "Alat Untuk Melelehkan Timah Solder." },
  { "en": "Apa Fungsi Dari Timah Solder?", "id": "Menyambungkan Komponen Elektronik Ke PCB." },
  { "en": "Apa Itu Arus Listrik Konvensional?", "id": "Aliran Muatan Positif Dari Potensial Tinggi." },
  { "en": "Apa Itu Aliran Elektron?", "id": "Aliran Muatan Negatif Atau Elektron." },
  { "en": "Apa Itu Daya Semu (Apparent Power)?", "id": "Perkalian Tegangan RMS Dengan Arus RMS." },
  { "en": "Apa Satuan Dari Daya Semu?", "id": "Volt-Ampere (VA)." },
  { "en": "Apa Itu Daya Reaktif (Reactive Power)?", "id": "Daya Yang Tersimpan Dalam Rangkaian." },
  { "en": "Apa Satuan Dari Daya Reaktif?", "id": "Volt-Ampere Reactive (VAR)." },
  { "en": "Apa Itu Efek Joule?", "id": "Energi Listrik Berubah Menjadi Panas." },
  { "en": "Apa Itu Jaringan Listrik (Grid)?", "id": "Sistem Interkoneksi Pembangkit Dan Distribusi." },
  { "en": "Apa Fungsi Dari Gardu Induk?", "id": "Mentransformasikan Tegangan Untuk Distribusi Listrik." },
  { "en": "Apa Itu Transduser?", "id": "Mengubah Satu Bentuk Energi Ke Lainnya." },
  { "en": "Apa Beda Tegangan Dan Beda Potensial?", "id": "Keduanya Adalah Istilah Yang Sama." },
  { "en": "Apa Itu Termokopel?", "id": "Sensor Suhu Yang Menghasilkan Tegangan." },
  { "en": "Bagaimana Cara Kerja Sekring Melebur?", "id": "Kawat Meleleh Ketika Arus Berlebih." },
  { "en": "Apa Itu Daya Nyata (Real Power)?", "id": "Daya Sebenarnya Yang Digunakan Beban." },
  { "en": "Apa Satuan Dari Daya Nyata?", "id": "Watt (W)." },
  { "en": "Apa Itu Listrik Statis?", "id": "Kumpulan Muatan Listrik Tidak Mengalir." },
  { "en": "Apa Fungsi Dari Dioda Zener?", "id": "Menstabilkan Tegangan DC." },
  { "en": "Apa Kepanjangan Dari SCR (Silicon Controlled Rectifier)?", "id": "Penyearah Terkendali Silikon." },
  { "en": "Apa Fungsi Utama Dari SCR?", "id": "Sebagai Sakelar Elektronik Daya Tinggi." },
  { "en": "Apa Kepanjangan Dari TRIAC (Triode for Alternating Current)?", "id": "Trioda Untuk Arus Bolak-Balik." },
  { "en": "Apa Fungsi Utama Dari TRIAC?", "id": "Mengendalikan Daya Listrik AC." },
  { "en": "Apa Kepanjangan Dari LDR (Light Dependent Resistor)?", "id": "Resistor Peka Cahaya." },
  { "en": "Bagaimana Prinsip Kerja LDR?", "id": "Hambatan Berubah Sesuai Intensitas Cahaya." },
  { "en": "Apa Fungsi Dari Fotodioda?", "id": "Mengubah Cahaya Menjadi Arus Listrik." },
  { "en": "Apa Kepanjangan Dari Op-Amp (Operational Amplifier)?", "id": "Penguat Operasional." },
  { "en": "Apa Fungsi Utama Op-Amp?", "id": "Menguatkan Sinyal Listrik Dengan Presisi." },
  { "en": "Apa Itu Rangkaian Penyearah (Rectifier)?", "id": "Mengubah Tegangan AC Menjadi DC." },
  { "en": "Apa Itu Penyearah Setengah Gelombang?", "id": "Hanya Menggunakan Setengah Siklus AC." },
  { "en": "Apa Itu Penyearah Gelombang Penuh?", "id": "Menggunakan Seluruh Siklus AC." },
  { "en": "Komponen Apa Yang Utama Dalam Penyearah?", "id": "Dioda." },
  { "en": "Apa Fungsi Filter Kapasitor Pada Penyearah?", "id": "Meratakan Tegangan DC." },
  { "en": "Apa Itu Rangkaian Pembagi Tegangan?", "id": "Menghasilkan Tegangan Output Lebih Rendah." },
  { "en": "Apa Itu Filter Lolos Bawah (Low-Pass Filter)?", "id": "Melewatkan Sinyal Frekuensi Rendah." },
  { "en": "Apa Itu Filter Lolos Atas (High-Pass Filter)?", "id": "Melewatkan Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Gerbang Logika (Logic Gate)?", "id": "Blok Dasar Sirkuit Digital." },
  { "en": "Apa Fungsi Dari Gerbang Logika AND?", "id": "Output Tinggi Jika Semua Input Tinggi." },
  { "en": "Apa Fungsi Dari Gerbang Logika OR?", "id": "Output Tinggi Jika Salah Satu Input Tinggi." },
  { "en": "Apa Fungsi Dari Gerbang Logika NOT?", "id": "Membalikkan Level Logika Input." },
  { "en": "Apa Nama Lain Gerbang Logika NOT?", "id": "Inverter." },
  { "en": "Apa Itu Sistem Bilangan Biner?", "id": "Sistem Bilangan Berbasis Dua (0,1)." },
  { "en": "Apa Satuan Terkecil Data Digital?", "id": "Bit." },
  { "en": "Berapa Jumlah Bit Dalam Satu Byte?", "id": "Delapan Bit." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Kontinu Yang Terus Berubah." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Diskret Berbasis Level Logika." },
  { "en": "Apa Kepanjangan Dari MCB (Miniature Circuit Breaker)?", "id": "Pemutus Sirkuit Miniatur." },
  { "en": "Apa Fungsi Dari MCB?", "id": "Melindungi Sirkuit Dari Beban Berlebih." },
  { "en": "Apa Perbedaan Sekring Dengan MCB?", "id": "MCB Dapat Digunakan Kembali (Direset)." },
  { "en": "Apa Kepanjangan Dari ELCB (Earth Leakage Circuit Breaker)?", "id": "Pemutus Sirkuit Kebocoran Tanah." },
  { "en": "Apa Fungsi Utama ELCB?", "id": "Melindungi Manusia Dari Sengatan Listrik." },
  { "en": "Apa Fungsi Dari Osiloskop?", "id": "Menampilkan Bentuk Gelombang Sinyal Listrik." },
  { "en": "Apa Itu Periode Gelombang?", "id": "Waktu Untuk Menyelesaikan Satu Siklus." },
  { "en": "Apa Hubungan Periode Dengan Frekuensi?", "id": "Periode Adalah Kebalikan Dari Frekuensi." },
  { "en": "Apa Itu Amplitudo Sinyal?", "id": "Nilai Puncak Dari Suatu Gelombang." },
  { "en": "Apa Itu Fasa Dalam Sinyal AC?", "id": "Pergeseran Posisi Gelombang Terhadap Waktu." },
  { "en": "Apa Itu Efisiensi Dalam Sistem Listrik?", "id": "Rasio Daya Output Terhadap Daya Input." },
  { "en": "Apa Satuan Dari Efisiensi?", "id": "Persentase (%)." },
  { "en": "Apa Itu Konduktivitas Listrik?", "id": "Kemampuan Bahan Menghantarkan Arus Listrik." },
  { "en": "Apa Kebalikan Dari Konduktivitas?", "id": "Resistivitas." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Yang Bergerak Per Langkah Sudut." },
  { "en": "Apa Itu Motor Servo?", "id": "Motor Dengan Kontrol Posisi Presisi." },
  { "en": "Apa Fungsi Dari Heatsink (Pendingin)?", "id": "Membuang Panas Dari Komponen Elektronik." },
  { "en": "Bahan Apa Yang Biasa Digunakan Heatsink?", "id": "Aluminium." },
  { "en": "Apa Itu Harmonik Dalam Sinyal Listrik?", "id": "Sinyal Pengganggu Kelipatan Frekuensi Dasar." },
  { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Upaya Memperbaiki Nilai Faktor Daya." },
  { "en": "Komponen Apa Untuk Koreksi Faktor Daya?", "id": "Bank Kapasitor." },
  { "en": "Apa Itu Thyristor?", "id": "Keluarga Semikonduktor Seperti SCR Dan TRIAC." },
  { "en": "Apa Fungsi Dari Gerbang Logika XOR?", "id": "Output Tinggi Jika Inputnya Berbeda." },
  { "en": "Apa Fungsi Dari Gerbang Logika NAND?", "id": "Kebalikan Dari Fungsi Gerbang AND." },
  { "en": "Apa Fungsi Dari Gerbang Logika NOR?", "id": "Kebalikan Dari Fungsi Gerbang OR." },
  { "en": "Apa Itu Bandwidth Dalam Elektronika?", "id": "Rentang Frekuensi Kerja Suatu Sistem." },
  { "en": "Apa Fungsi Generator Sinyal?", "id": "Menghasilkan Berbagai Bentuk Sinyal Uji." },
  { "en": "Apa Itu Noise (Derau) Listrik?", "id": "Sinyal Listrik Yang Tidak Diinginkan." },
  { "en": "Apa Itu Atenuasi Sinyal?", "id": "Pelemahan Kekuatan Sinyal Listrik." },
  { "en": "Apa Itu Penguat (Amplifier)?", "id": "Rangkaian Untuk Menguatkan Sinyal Lemah." },
  { "en": "Apa Itu Gain (Penguatan)?", "id": "Ukuran Seberapa Besar Sinyal Dikuatkan." },
  { "en": "Apa Itu Umpan Balik (Feedback)?", "id": "Pengambilan Sebagian Sinyal Output Ke Input." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Sistem Pembangkitan, Transmisi, Dan Distribusi." },
  { "en": "Apa Itu Transmisi Listrik?", "id": "Penyaluran Listrik Jarak Jauh." },
  { "en": "Mengapa Transmisi Menggunakan Tegangan Tinggi?", "id": "Untuk Mengurangi Kerugian Daya Listrik." },
  { "en": "Apa Itu Distribusi Listrik?", "id": "Penyaluran Listrik Ke Pelanggan Akhir." },
  { "en": "Apa Itu PLC (Programmable Logic Controller)?", "id": "Komputer Digital Untuk Otomasi Industri." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Kecil Dalam Satu Chip IC." },
  { "en": "Apa Beda Mikroprosesor Dan Mikrokontroler?", "id": "Mikrokontroler Memiliki Memori, Port I/O." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter)?", "id": "Mengubah Sinyal Analog Menjadi Digital." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter)?", "id": "Mengubah Sinyal Digital Menjadi Analog." },
  { "en": "Apa Itu Medan Listrik?", "id": "Daerah Pengaruh Di Sekitar Muatan Listrik." },
  { "en": "Apa Itu Medan Magnet?", "id": "Daerah Pengaruh Di Sekitar Magnet." },
  { "en": "Siapa Penemu Induksi Elektromagnetik?", "id": "Michael Faraday." },
  { "en": "Apa Itu Induktansi Diri?", "id": "Sifat Kumparan Menghasilkan GGL Induksi." },
  { "en": "Apa Itu Resonansi Dalam Rangkaian RLC?", "id": "Reaktansi Induktif Sama Dengan Kapasitif." },
  { "en": "Apa Itu Kulit Kabel (Insulation)?", "id": "Lapisan Pelindung Non-Konduktif Pada Kabel." },
  { "en": "Apa Warna Kabel Fasa Di Indonesia?", "id": "Hitam, Cokelat, Abu-Abu." },
  { "en": "Apa Warna Kabel Netral Di Indonesia?", "id": "Biru." },
  { "en": "Apa Warna Kabel Ground Di Indonesia?", "id": "Hijau-Kuning." },
  { "en": "Apa Itu Termistor?", "id": "Resistor Yang Nilainya Peka Terhadap Suhu." },
  { "en": "Apa Itu Varistor?", "id": "Resistor Yang Nilainya Tergantung Tegangan." },
  { "en": "Fungsi Varistor Dalam Rangkaian?", "id": "Melindungi Rangkaian Dari Lonjakan Tegangan." },
  { "en": "Apa Itu Rangkaian Flip-Flop?", "id": "Rangkaian Digital Penyimpan Satu Bit Data." },
  { "en": "Apa Itu Osilasi Dalam Rangkaian?", "id": "Perubahan Periodik Antara Dua Keadaan." },
  { "en": "Apa Itu Sumber Tegangan Ideal?", "id": "Sumber Dengan Hambatan Dalam Nol." },
  { "en": "Apa Itu Sumber Arus Ideal?", "id": "Sumber Dengan Hambatan Dalam Tak Terhingga." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus AC Cenderung Mengalir Di Permukaan." },
  { "en": "Apa Itu Sakelar SPST (Single Pole, Single Throw)?", "id": "Sakelar On-Off Paling Sederhana." },
  { "en": "Apa Itu Sakelar SPDT (Single Pole, Double Throw)?", "id": "Sakelar Dengan Satu Input, Dua Output." },
  { "en": "Apa Itu Solenoida?", "id": "Kumparan Kawat Yang Menghasilkan Medan Magnet." },
  { "en": "Apa Itu Elektromagnet?", "id": "Magnet Yang Dibuat Dengan Aliran Listrik." },
  { "en": "Apa Itu Hambatan Jenis (Resistivity)?", "id": "Ukuran Kemampuan Bahan Menghambat Arus." },
  { "en": "Apa Itu Superkonduktor?", "id": "Bahan Dengan Hambatan Listrik Nol." },
  { "en": "Apa Itu Arus Eddy (Eddy Current)?", "id": "Arus Berputar Dalam Konduktor." },
  { "en": "Apa Kerugian Dari Arus Eddy?", "id": "Menimbulkan Panas Dan Kehilangan Energi." },
  { "en": "Apa Itu Dielektrik Pada Kapasitor?", "id": "Bahan Isolator Antara Dua Pelat." },
  { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Membentuk Garis Medan Magnet." },
  { "en": "Apa Itu Feromagnetik?", "id": "Bahan Yang Dapat Ditarik Magnet Kuat." },
  { "en": "Apa Fungsi Clamp Meter?", "id": "Mengukur Arus Tanpa Memutus Sirkuit." },
  { "en": "Apa Itu Polaritas Dalam Listrik DC?", "id": "Menunjukkan Adanya Kutub Positif, Negatif." },
  { "en": "Apa Itu Common Anode Pada LED?", "id": "Beberapa LED Dengan Kaki Anoda Terhubung." },
  { "en": "Apa Kepanjangan Dari MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor)?", "id": "Transistor Efek Medan Semikonduktor Oksida Logam." },
  { "en": "Apa Saja Tiga Terminal Pada MOSFET (Metal-Oxide-Semiconductor Field-Effect Transistor)?", "id": "Gate, Drain, Dan Source." },
  { "en": "Apa Kepanjangan Dari JFET (Junction Field-Effect Transistor)?", "id": "Transistor Efek Medan Simpangan." },
  { "en": "Apa Kepanjangan Dari IGBT (Insulated-Gate Bipolar Transistor)?", "id": "Transistor Bipolar Gerbang Terisolasi." },
  { "en": "Apa Fungsi Dari Optocoupler (Optoisolator)?", "id": "Mengisolasi Dua Bagian Rangkaian Secara Elektrik." },
  { "en": "Apa Itu Osilator Kristal (Crystal Oscillator)?", "id": "Osilator Dengan Frekuensi Sangat Stabil." },
  { "en": "Apa Fungsi Dari IC (Integrated Circuit) Regulator Tegangan 7805?", "id": "Menghasilkan Output Tegangan Stabil 5 Volt." },
  { "en": "Apa Itu Seven-Segment Display?", "id": "Komponen Penampil Angka Digital." },
  { "en": "Apa Kepanjangan Dari PWM (Pulse Width Modulation)?", "id": "Modulasi Lebar Pulsa." },
  { "en": "Apa Fungsi Utama Dari Sinyal PWM (Pulse Width Modulation)?", "id": "Mengontrol Daya Rata-Rata Ke Beban." },
  { "en": "Apa Itu Duty Cycle Dalam Sinyal PWM (Pulse Width Modulation)?", "id": "Rasio Waktu ON Terhadap Total Periode." },
  { "en": "Apa Itu Teorema Thevenin?", "id": "Menyederhanakan Rangkaian Menjadi Sumber Tegangan Seri." },
  { "en": "Apa Itu Teorema Norton?", "id": "Menyederhanakan Rangkaian Menjadi Sumber Arus Paralel." },
  { "en": "Apa Inti Dari Teorema Superposisi?", "id": "Menganalisis Rangkaian Dengan Satu Sumber Aktif." },
  { "en": "Apa Fungsi Dari LCR Meter?", "id": "Mengukur Nilai Induktor, Kapasitor, Resistor." },
  { "en": "Apa Itu Inverter DC (Direct Current) Ke AC (Alternating Current)?", "id": "Mengubah Tegangan DC Menjadi Tegangan AC." },
  { "en": "Apa Kepanjangan Dari UPS (Uninterruptible Power Supply)?", "id": "Suplai Daya Bebas Gangguan." },
  { "en": "Apa Fungsi Utama Dari UPS (Uninterruptible Power Supply)?", "id": "Memberikan Cadangan Listrik Saat Pemadaman." },
  { "en": "Apa Itu Tabel Kebenaran (Truth Table)?", "id": "Tabel Output Gerbang Logika Untuk Input." },
  { "en": "Apa Itu Aljabar Boolean?", "id": "Matematika Untuk Menganalisis Rangkaian Logika." },
  { "en": "Apa Itu Multiplexer (MUX)?", "id": "Memilih Satu Dari Banyak Sinyal Input." },
  { "en": "Apa Itu Demultiplexer (DEMUX)?", "id": "Mengirim Satu Input Ke Banyak Output." },
  { "en": "Apa Itu Encoder Dalam Rangkaian Digital?", "id": "Mengubah Sinyal Aktif Ke Kode Biner." },
  { "en": "Apa Itu Decoder Dalam Rangkaian Digital?", "id": "Mengubah Kode Biner Ke Sinyal Aktif." },
  { "en": "Apa Itu Display Common Cathode Pada LED (Light Emitting Diode)?", "id": "Beberapa LED Dengan Kaki Katoda Terhubung." },
  { "en": "Apa Itu Phototransistor?", "id": "Transistor Yang Dikendalikan Oleh Intensitas Cahaya." },
  { "en": "Apa Satuan Dari Konstanta Dielektrik?", "id": "Tidak Memiliki Satuan (Tanpa Dimensi)." },
  { "en": "Apa Itu Histeresis?", "id": "Ketergantungan Output Pada Sejarah Input Sebelumnya." },
  { "en": "Apa Itu Latch Dalam Rangkaian Digital?", "id": "Jenis Memori Yang Menyimpan Satu Bit." },
  { "en": "Apa Itu Register Geser (Shift Register)?", "id": "Rangkaian Untuk Menyimpan, Menggeser Data Biner." },
  { "en": "Apa Itu Rangkaian Counter (Pencacah)?", "id": "Menghitung Jumlah Pulsa Sinyal Clock." },
  { "en": "Apa Itu Sinyal Clock Dalam Sistem Digital?", "id": "Sinyal Periodik Untuk Sinkronisasi Operasi." },
  { "en": "Apa Itu Rise Time Sinyal Digital?", "id": "Waktu Sinyal Naik Dari Rendah Ke Tinggi." },
  { "en": "Apa Itu Fall Time Sinyal Digital?", "id": "Waktu Sinyal Turun Dari Tinggi Ke Rendah." },
  { "en": "Apa Itu TTL (Transistor-Transistor Logic)?", "id": "Keluarga IC (Integrated Circuit) Logika Berbasis Transistor." },
  { "en": "Apa Itu CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Keluarga IC (Integrated Circuit) Logika Berbasis MOSFET." },
  { "en": "Apa Keuntungan Utama Logika CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Konsumsi Daya Sangat Rendah." },
  { "en": "Apa Itu Catu Daya (Power Supply)?", "id": "Perangkat Penyedia Energi Listrik Untuk Sistem." },
  { "en": "Apa Itu SMPS (Switch-Mode Power Supply)?", "id": "Catu Daya Dengan Efisiensi Sangat Tinggi." },
  { "en": "Apa Beda Trafo Step-Up Dan Step-Down?", "id": "Step-Up Menaikkan, Step-Down Menurunkan Tegangan." },
  { "en": "Apa Itu Inti Ferit Pada Trafo?", "id": "Material Inti Untuk Aplikasi Frekuensi Tinggi." },
  { "en": "Apa Itu Autotransformer (Autotrafo)?", "id": "Trafo Dengan Hanya Satu Lilitan Kawat." },
  { "en": "Apa Itu Brownout Dalam Sistem Tenaga?", "id": "Penurunan Tegangan Listrik Jangka Pendek." },
  { "en": "Apa Itu Blackout Dalam Sistem Tenaga?", "id": "Pemadaman Listrik Total Di Suatu Area." },
  { "en": "Apa Itu Beban Resistif?", "id": "Beban Yang Hanya Terdiri Dari Resistor." },
  { "en": "Apa Itu Beban Induktif?", "id": "Beban Yang Memiliki Komponen Induktor (Motor)." },
  { "en": "Apa Itu Beban Kapasitif?", "id": "Beban Yang Memiliki Komponen Kapasitor." },
  { "en": "Apa Itu Busbar Dalam Panel Listrik?", "id": "Batang Konduktor Untuk Distribusi Daya." },
  { "en": "Apa Fungsi Dari Kontak Magnetik (Contactor)?", "id": "Sakelar Daya Besar Dikendalikan Sinyal Kecil." },
  { "en": "Apa Itu Thermal Overload Relay?", "id": "Pelindung Motor Dari Panas Berlebih." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Jenis Flash?", "id": "Jenis Konverter Analog-Digital Paling Cepat." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Jenis SAR (Successive Approximation Register)?", "id": "Jenis ADC Umum Dengan Keseimbangan Kecepatan." },
  { "en": "Apa Itu Aliasing Dalam Pemrosesan Sinyal?", "id": "Kesalahan Akibat Frekuensi Sampling Terlalu Rendah." },
  { "en": "Apa Bunyi Teorema Sampling Nyquist?", "id": "Sampling Harus Dua Kali Frekuensi Sinyal." },
  { "en": "Apa Itu Open Circuit (Rangkaian Terbuka)?", "id": "Jalur Listrik Yang Terputus Total." },
  { "en": "Berapa Nilai Arus Pada Rangkaian Terbuka?", "id": "Nol." },
  { "en": "Berapa Nilai Tegangan Pada Hubung Singkat Ideal?", "id": "Nol." },
  { "en": "Apa Itu Slew Rate Pada Op-Amp (Operational Amplifier)?", "id": "Kecepatan Perubahan Maksimum Tegangan Output." },
  { "en": "Apa Itu CMRR (Common-Mode Rejection Ratio)?", "id": "Kemampuan Op-Amp (Operational Amplifier) Menolak Sinyal Common-Mode." },
  { "en": "Apa Itu Sumber Listrik Terbarukan?", "id": "Sumber Energi Dari Alam (Matahari, Angin)." },
  { "en": "Bagaimana Panel Surya Menghasilkan Listrik?", "id": "Menggunakan Efek Fotovoltaik." },
  { "en": "Apa Itu Dioda Bypass Pada Panel Surya?", "id": "Melindungi Sel Surya Dari Efek Bayangan." },
  { "en": "Apa Itu Turbin Angin?", "id": "Mengubah Energi Kinetik Angin Menjadi Listrik." },
  { "en": "Apa Itu Amplifier Kelas A?", "id": "Amplifier Dengan Fidelitas Tinggi, Efisiensi Rendah." },
  { "en": "Apa Itu Amplifier Kelas B?", "id": "Amplifier Dengan Efisiensi Baik, Ada Distorsi." },
  { "en": "Apa Itu Amplifier Kelas AB?", "id": "Gabungan Keuntungan Kelas A Dan B." },
  { "en": "Apa Itu Amplifier Kelas D?", "id": "Amplifier Switching Dengan Efisiensi Sangat Tinggi." },
  { "en": "Apa Itu Distorsi Dalam Sinyal Audio?", "id": "Perubahan Bentuk Gelombang Sinyal Asli." },
  { "en": "Apa Kepanjangan Dari THD (Total Harmonic Distortion)?", "id": "Total Distorsi Harmonik." },
  { "en": "Apa Itu SNR (Signal-to-Noise Ratio)?", "id": "Rasio Kekuatan Sinyal Terhadap Derau." },
  { "en": "Apa Itu Decibel (dB)?", "id": "Satuan Logaritmik Untuk Membandingkan Rasio Daya." },
  { "en": "Apa Itu Filter Band-Pass?", "id": "Melewatkan Sinyal Dalam Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Filter Band-Stop (Notch Filter)?", "id": "Menolak Sinyal Dalam Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Q Factor (Faktor Kualitas)?", "id": "Ukuran Selektivitas Rangkaian Resonansi." },
  { "en": "Apa Itu Rangkaian Terintegrasi (IC) Monolitik?", "id": "Seluruh Rangkaian Dibuat Pada Satu Substrat." },
  { "en": "Apa Itu Rangkaian Hibrida?", "id": "Kombinasi Komponen Diskrit, Teknologi IC (Integrated Circuit)." },
  { "en": "Apa Itu ESD (Electrostatic Discharge)?", "id": "Pelepasan Muatan Listrik Statis Tiba-Tiba." },
  { "en": "Mengapa ESD (Electrostatic Discharge) Berbahaya Bagi Komponen Elektronik?", "id": "Dapat Merusak Sirkuit Internal Yang Sensitif." },
  { "en": "Apa Fungsi Gelang Anti-Statis?", "id": "Mencegah Kerusakan Akibat ESD (Electrostatic Discharge)." },
  { "en": "Apa Itu Logic Probe?", "id": "Alat Uji Untuk Level Logika (Tinggi/Rendah)." },
  { "en": "Apa Itu Logic Analyzer?", "id": "Menganalisis Banyak Sinyal Digital Secara Bersamaan." },
  { "en": "Apa Itu Spectrum Analyzer?", "id": "Menampilkan Sinyal Dalam Domain Frekuensi." },
  { "en": "Apa Itu Permitivitas?", "id": "Kemampuan Bahan Menyimpan Energi Medan Listrik." },
  { "en": "Apa Itu Arus Mula (Inrush Current)?", "id": "Lonjakan Arus Saat Perangkat Dinyalakan." },
  { "en": "Apa Itu Kapasitor Elektrolit (Elco)?", "id": "Kapasitor Terpolarisasi Dengan Kapasitansi Tinggi." },
  { "en": "Apa Tanda Polaritas Pada Elco (Kapasitor Elektrolit)?", "id": "Tanda Negatif (-) Di Sisi Bodi." },
  { "en": "Apa Itu Kapasitor Keramik?", "id": "Kapasitor Non-Polar Untuk Frekuensi Tinggi." },
  { "en": "Apa Itu Ferrite Bead?", "id": "Komponen Pasif Penekan Noise Frekuensi Tinggi." },
  { "en": "Apa Itu Terminal Blok?", "id": "Konektor Untuk Menghubungkan Beberapa Kabel Listrik." },
  { "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Dengan Konduktor Pusat Dan Pelindung." },
  { "en": "Apa Fungsi Pelindung Pada Kabel Koaksial?", "id": "Melindungi Sinyal Dari Interferensi Elektromagnetik." },
  { "en": "Apa Kepanjangan Dari EMI (Electromagnetic Interference)?", "id": "Interferensi Elektromagnetik." },
  { "en": "Apa Itu Kandang Faraday (Faraday Cage)?", "id": "Selungkup Untuk Memblokir Medan Elektromagnetik." },
  { "en": "Apa Itu Kode Warna Resistor?", "id": "Gelang Warna Penanda Nilai Resistansi, Toleransi." },
  { "en": "Berapa Nilai Toleransi Resistor Warna Emas?", "id": "Plus Minus Lima Persen (±5%)." },
  { "en": "Berapa Nilai Toleransi Resistor Warna Perak?", "id": "Plus Minus Sepuluh Persen (±10%)." },
  { "en": "Apa Itu Jumper Pada PCB (Printed Circuit Board)?", "id": "Kabel Untuk Membuat Koneksi Manual." },
  { "en": "Apa Itu Via Pada PCB (Printed Circuit Board)?", "id": "Lubang Konduktif Penghubung Antar Lapisan PCB." },
  { "en": "Apa Itu Solder Mask Pada PCB (Printed Circuit Board)?", "id": "Lapisan Pelindung Terhadap Oksidasi, Hubung Singkat." },
  { "en": "Apa Itu Silkscreen Pada PCB (Printed Circuit Board)?", "id": "Teks Dan Simbol Putih Pada PCB." },
  { "en": "Apa Kepanjangan Dari AM (Amplitude Modulation)?", "id": "Modulasi Amplitudo." },
  { "en": "Bagaimana Prinsip Kerja AM (Amplitude Modulation)?", "id": "Amplitudo Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Apa Kepanjangan Dari FM (Frequency Modulation)?", "id": "Modulasi Frekuensi." },
  { "en": "Bagaimana Prinsip Kerja FM (Frequency Modulation)?", "id": "Frekuensi Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Mana Yang Lebih Tahan Derau, AM Atau FM?", "id": "FM (Frequency Modulation) Lebih Tahan Derau." },
  { "en": "Apa Itu Sinyal Pembawa (Carrier Wave)?", "id": "Gelombang Frekuensi Tinggi Pembawa Informasi." },
  { "en": "Apa Fungsi Dasar Sebuah Antena?", "id": "Mengubah Sinyal Listrik Menjadi Gelombang Elektromagnetik." },
  { "en": "Apa Itu Antena Dipol?", "id": "Antena Sederhana Terdiri Dari Dua Elemen." },
  { "en": "Apa Itu Pola Radiasi Antena?", "id": "Pola Arah Pancaran Energi Dari Antena." },
  { "en": "Apa Itu Penguatan Antena (Antenna Gain)?", "id": "Kemampuan Memfokuskan Energi Arah Tertentu." },
  { "en": "Apa Itu Kabel Twisted Pair?", "id": "Sepasang Kabel Yang Saling Dililitkan." },
  { "en": "Mengapa Kabel Twisted Pair Dililitkan?", "id": "Untuk Mengurangi Interferensi Elektromagnetik." },
  { "en": "Apa Itu Impedansi Karakteristik Saluran Transmisi?", "id": "Rasio Tegangan Terhadap Arus Gelombang Berjalan." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Material Menghasilkan Tegangan Saat Ditekan." },
  { "en": "Apa Itu Efek Seebeck?", "id": "Perbedaan Suhu Menghasilkan Tegangan Listrik." },
  { "en": "Apa Itu Termokopel?", "id": "Sensor Suhu Berdasarkan Efek Seebeck." },
  { "en": "Apa Itu Strain Gauge?", "id": "Sensor Untuk Mengukur Regangan Mekanis." },
  { "en": "Bagaimana Prinsip Kerja Mikrofon?", "id": "Mengubah Gelombang Suara Menjadi Sinyal Listrik." },
  { "en": "Bagaimana Prinsip Kerja Pengeras Suara (Loudspeaker)?", "id": "Mengubah Sinyal Listrik Menjadi Gelombang Suara." },
  { "en": "Apa Kepanjangan Dari RAM (Random-Access Memory)?", "id": "Memori Akses Acak." },
  { "en": "Apa Sifat Utama Dari RAM (Random-Access Memory)?", "id": "Volatile, Data Hilang Saat Daya Mati." },
  { "en": "Apa Kepanjangan Dari ROM (Read-Only Memory)?", "id": "Memori Hanya Baca." },
  { "en": "Apa Sifat Utama Dari ROM (Read-Only Memory)?", "id": "Non-Volatile, Data Tetap Tanpa Daya." },
  { "en": "Apa Kepanjangan Dari EEPROM (Electrically Erasable Programmable Read-Only Memory)?", "id": "ROM Terprogram Yang Dapat Dihapus Elektrik." },
  { "en": "Apa Itu Konverter Buck?", "id": "Menurunkan Level Tegangan DC (Direct Current)." },
  { "en": "Apa Itu Konverter Boost?", "id": "Menaikkan Level Tegangan DC (Direct Current)." },
  { "en": "Apa Kepanjangan Dari GFCI (Ground Fault Circuit Interrupter)?", "id": "Pemutus Sirkuit Gangguan Tanah." },
  { "en": "Apa Fungsi Utama GFCI (Ground Fault Circuit Interrupter)?", "id": "Melindungi Dari Sengatan Akibat Arus Bocor." },
  { "en": "Apa Itu Tes Kontinuitas Pada Multimeter?", "id": "Memeriksa Apakah Ada Jalur Konduktif Tersambung." },
  { "en": "Apa Kepanjangan Dari LVDT (Linear Variable Differential Transformer)?", "id": "Trafo Diferensial Variabel Linear." },
  { "en": "Apa Fungsi Utama LVDT (Linear Variable Differential Transformer)?", "id": "Mengukur Perpindahan Atau Posisi Linear." },
  { "en": "Apa Itu Sistem Bilangan Heksadesimal?", "id": "Sistem Bilangan Berbasis Enam Belas." },
  { "en": "Apa Kepanjangan Dari BCD (Binary Coded Decimal)?", "id": "Desimal Yang Dikodekan Secara Biner." },
  { "en": "Apa Kepanjangan Dari ASCII (American Standard Code for Information Interchange)?", "id": "Kode Standar Amerika Untuk Pertukaran Informasi." },
  { "en": "Apa Itu Paritas Bit (Parity Bit)?", "id": "Bit Tambahan Untuk Pengecekan Kesalahan Data." },
  { "en": "Apa Itu Baud Rate?", "id": "Jumlah Perubahan Simbol Per Detik." },
  { "en": "Apa Beda Bit Rate Dan Baud Rate?", "id": "Bit Rate Bisa Lebih Tinggi Dari Baud Rate." },
  { "en": "Apa Itu Dioda Schottky?", "id": "Dioda Dengan Tegangan Maju Sangat Rendah." },
  { "en": "Apa Keuntungan Utama Dioda Schottky?", "id": "Kecepatan Switching Sangat Tinggi." },
  { "en": "Apa Itu DIAC (Diode for Alternating Current)?", "id": "Dioda Pemicu Untuk Arus Bolak-Balik." },
  { "en": "Apa Fungsi DIAC (Diode for Alternating Current)?", "id": "Memicu Komponen Lain Seperti TRIAC Atau SCR." },
  { "en": "Apa Itu Ukuran Konduktor AWG (American Wire Gauge)?", "id": "Sistem Standar Ukuran Diameter Kawat." },
  { "en": "Semakin Kecil Nomor AWG (American Wire Gauge), Berarti Kawat?", "id": "Semakin Tebal Dan Berarus Lebih Besar." },
  { "en": "Apa Itu Pipa Conduit Listrik?", "id": "Pipa Pelindung Untuk Instalasi Kabel Listrik." },
  { "en": "Apa Itu Kotak Sambung (Junction Box)?", "id": "Kotak Pelindung Untuk Sambungan Kabel Listrik." },
  { "en": "Apa Itu Dioda Varactor (Varicap)?", "id": "Dioda Dengan Kapasitansi Berubah Sesuai Tegangan." },
  { "en": "Apa Aplikasi Dioda Varactor?", "id": "Penalaan Frekuensi Pada Rangkaian Radio." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian RC (Resistor-Capacitor)?", "id": "Waktu Pengisian Atau Pengosongan Kapasitor." },
  { "en": "Apa Rumus Konstanta Waktu Rangkaian RC (Resistor-Capacitor)?", "id": "Tau (τ) = R x C." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian RL (Resistor-Inductor)?", "id": "Waktu Arus Mencapai Nilai Maksimumnya." },
  { "en": "Apa Rumus Konstanta Waktu Rangkaian RL (Resistor-Inductor)?", "id": "Tau (τ) = L / R." },
  { "en": "Apa Itu Crosstalk Pada Kabel?", "id": "Gangguan Sinyal Antar Pasangan Kabel Berdekatan." },
  { "en": "Apa Itu Waveguide (Pemandu Gelombang)?", "id": "Struktur Pipa Logam Pemandu Gelombang Mikro." },
  { "en": "Apa Itu Efek Peltier?", "id": "Aliran Arus Menimbulkan Perbedaan Suhu." },
  { "en": "Apa Aplikasi Dari Efek Peltier?", "id": "Pendingin Termoelektrik Tanpa Bagian Bergerak." },
  { "en": "Apa Itu Akselerometer?", "id": "Sensor Untuk Mengukur Percepatan Dan Getaran." },
  { "en": "Apa Itu Degaussing?", "id": "Proses Menghilangkan Medan Magnet Yang Tidak Diinginkan." },
  { "en": "Apa Itu Reluktansi Magnetik?", "id": "Hambatan Material Terhadap Pembentukan Medan Magnet." },
  { "en": "Apa Itu Koersivitas Magnetik?", "id": "Kemampuan Material Menahan Demagnetisasi Eksternal." },
  { "en": "Apa Itu Material Ferrimagnetik?", "id": "Material Dengan Sifat Magnetik Seperti Ferrit." },
  { "en": "Apa Itu Cache Memory?", "id": "Memori Kecil Cepat Antara CPU Dan RAM." },
  { "en": "Apa Kepanjangan Dari CPU (Central Processing Unit)?", "id": "Unit Pemrosesan Pusat." },
  { "en": "Apa Kepanjangan Dari FPGA (Field-Programmable Gate Array)?", "id": "Larik Gerbang Yang Dapat Diprogram Lapangan." },
  { "en": "Apa Itu Bahasa Assembly?", "id": "Bahasa Pemrograman Tingkat Rendah Untuk Prosesor." },
  { "en": "Apa Itu Kompilator (Compiler)?", "id": "Menerjemahkan Kode Sumber Ke Kode Mesin." },
  { "en": "Apa Itu Interpreter?", "id": "Mengeksekusi Kode Program Baris Per Baris." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Permanen Dalam Perangkat Keras." },
  { "en": "Apa Itu Bus Data Dalam Komputer?", "id": "Jalur Untuk Transfer Data Antar Komponen." },
  { "en": "Apa Itu Bus Alamat (Address Bus)?", "id": "Jalur Untuk Menentukan Lokasi Memori." },
  { "en": "Apa Itu Bus Kontrol (Control Bus)?", "id": "Mengirimkan Sinyal Perintah Dan Kontrol." },
  { "en": "Apa Itu DMA (Direct Memory Access)?", "id": "Akses Memori Langsung Tanpa Melalui CPU." },
  { "en": "Apa Itu Sinyal Diferensial?", "id": "Transmisi Data Menggunakan Dua Sinyal Komplementer." },
  { "en": "Apa Keuntungan Sinyal Diferensial?", "id": "Sangat Tahan Terhadap Gangguan Derau (Noise)." },
  { "en": "Apa Itu Impedansi Matching?", "id": "Menyesuaikan Impedansi Sumber Dan Beban." },
  { "en": "Mengapa Impedansi Matching Penting?", "id": "Untuk Transfer Daya Maksimal, Mengurangi Pantulan." },
  { "en": "Apa Itu SWR (Standing Wave Ratio)?", "id": "Rasio Gelombang Berdiri Pada Saluran Transmisi." },
  { "en": "Berapa Nilai Ideal SWR (Standing Wave Ratio)?", "id": "Satu Banding Satu (1:1)." },
  { "en": "Apa Itu Dioda Tunnel?", "id": "Dioda Yang Menunjukkan Sifat Resistansi Negatif." },
  { "en": "Apa Itu Dioda PIN?", "id": "Dioda Dengan Lapisan Intrinsik Di Antara P-N." },
  { "en": "Apa Aplikasi Dioda PIN?", "id": "Sakelar Frekuensi Radio, Atenuator Variabel." },
  { "en": "Apa Itu Induktor Inti Udara (Air-Core)?", "id": "Induktor Tanpa Material Inti Feromagnetik." },
  { "en": "Kapan Induktor Inti Udara Digunakan?", "id": "Pada Aplikasi Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Kapasitor Variabel (Varco)?", "id": "Kapasitor Yang Nilainya Dapat Diubah Manual." },
  { "en": "Apa Itu EMF (Electromotive Force)?", "id": "Nama Lain Untuk Tegangan Atau GGL." },
  { "en": "Apa Itu Elektrolisis?", "id": "Penguraian Senyawa Kimia Oleh Arus Listrik." },
  { "en": "Apa Itu Anodisasi?", "id": "Proses Pelapisan Oksida Pelindung Pada Logam." },
  { "en": "Apa Itu Galvanisasi?", "id": "Proses Pelapisan Logam Dengan Seng." },
  { "en": "Apa Itu Proteksi Katodik (Cathodic Protection)?", "id": "Teknik Melindungi Logam Dari Korosi." },
  { "en": "Apa Itu Full Adder?", "id": "Rangkaian Digital Penjumlah Tiga Bit Input." },
  { "en": "Apa Itu Half Adder?", "id": "Rangkaian Digital Penjumlah Dua Bit Input." },
  { "en": "Apa Itu Ripple Carry Adder?", "id": "Adder Dengan Propagasi Carry-Out Berurutan." },
  { "en": "Apa Itu Look-Ahead Carry Adder?", "id": "Adder Dengan Sirkuit Prediksi Carry Cepat." },
  { "en": "Apa Itu Mesin Keadaan (State Machine)?", "id": "Model Komputasi Abstrak Dengan Keadaan Terbatas." },
  { "en": "Apa Itu Resistor Pull-up?", "id": "Memberi Level Logika Tinggi Saat Input Mengambang." },
  { "en": "Apa Itu Resistor Pull-down?", "id": "Memberi Level Logika Rendah Saat Input Mengambang." },
  { "en": "Apa Itu Output Open Collector?", "id": "Output Transistor Tanpa Terhubung Ke Tegangan Positif." },
  { "en": "Apa Itu Rangkaian Crowbar?", "id": "Rangkaian Proteksi Terhadap Tegangan Berlebih." },
  { "en": "Apa Itu Rangkaian Snubber?", "id": "Rangkaian Peredam Lonjakan Tegangan Saat Switching." },
  { "en": "Apa Itu Rangkaian H-Bridge?", "id": "Rangkaian Elektronik Pengendali Arah Motor DC." },
  { "en": "Apa Itu Dioda Flyback?", "id": "Dioda Pelindung Dari Lonjakan Tegangan Induktif." },
  { "en": "Apa Kepanjangan Dari BLDC (Brushless DC) Motor?", "id": "Motor DC (Direct Current) Tanpa Sikat." },
  { "en": "Apa Keuntungan Motor BLDC (Brushless DC)?", "id": "Efisiensi Tinggi Dan Perawatan Rendah." },
  { "en": "Apa Itu Motor Induksi AC (Alternating Current)?", "id": "Motor AC Berdasarkan Induksi Elektromagnetik." },
  { "en": "Apa Itu Slip Pada Motor Induksi?", "id": "Perbedaan Kecepatan Antara Rotor Dan Medan Magnet." },
  { "en": "Apa Itu Motor Sinkron?", "id": "Motor Dengan Kecepatan Rotor Sinkron Frekuensi." },
  { "en": "Apa Itu Transformasi Fourier?", "id": "Menguraikan Sinyal Menjadi Komponen Frekuensinya." },
  { "en": "Apa Kepanjangan Dari DSP (Digital Signal Processor)?", "id": "Prosesor Sinyal Digital." },
  { "en": "Apa Fungsi Utama DSP (Digital Signal Processor)?", "id": "Memproses Sinyal Digital Secara Cepat." },
  { "en": "Apa Itu Kuantisasi Dalam Sinyal Digital?", "id": "Memetakan Nilai Sampel Ke Level Diskret." },
  { "en": "Apa Itu Sistem Kontrol Loop Terbuka?", "id": "Sistem Kontrol Tanpa Umpan Balik (Feedback)." },
  { "en": "Apa Itu Sistem Kontrol Loop Tertutup?", "id": "Sistem Kontrol Yang Menggunakan Umpan Balik (Feedback)." },
  { "en": "Apa Kepanjangan Dari PID (Proportional-Integral-Derivative) Controller?", "id": "Pengontrol Proporsional-Integral-Derivatif." },
  { "en": "Apa Fungsi Aksi Proporsional Pada Kontroler PID?", "id": "Mengoreksi Error Proporsional Terhadap Nilai Error." },
  { "en": "Apa Fungsi Aksi Integral Pada Kontroler PID?", "id": "Menghilangkan Error Kondisi Tunak (Steady-State)." },
  { "en": "Apa Fungsi Aksi Derivatif Pada Kontroler PID?", "id": "Memprediksi Error, Meredam Osilasi." },
  { "en": "Apa Itu Semikonduktor Intrinsik?", "id": "Semikonduktor Murni Tanpa Bahan Tambahan." },
  { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Yang Diberi Bahan Tambahan (Doping)." },
  { "en": "Apa Itu Doping Dalam Semikonduktor?", "id": "Proses Menambah Ketidakmurnian Untuk Mengubah Sifat Listrik." },
  { "en": "Apa Itu Semikonduktor Tipe-N?", "id": "Semikonduktor Dengan Kelebihan Elektron Pembawa Muatan." },
  { "en": "Apa Itu Semikonduktor Tipe-P?", "id": "Semikonduktor Dengan Kelebihan Lubang (Hole) Pembawa Muatan." },
  { "en": "Apa Itu Simpangan P-N (P-N Junction)?", "id": "Batas Pertemuan Antara Semikonduktor Tipe-P, Tipe-N." },
  { "en": "Apa Itu Daerah Deplesi (Depletion Region)?", "id": "Daerah Sekitar Simpangan P-N Tanpa Pembawa Muatan." },
  { "en": "Apa Kepanjangan Dari I2C (Inter-Integrated Circuit)?", "id": "Sirkuit Antar Terintegrasi." },
  { "en": "Berapa Jumlah Kabel Utama Protokol I2C?", "id": "Dua Kabel (SDA Dan SCL)." },
  { "en": "Apa Kepanjangan Dari SPI (Serial Peripheral Interface)?", "id": "Antarmuka Periferal Serial." },
  { "en": "Apa Kepanjangan Dari UART (Universal Asynchronous Receiver-Transmitter)?", "id": "Penerima-Pemancar Asinkron Universal." },
  { "en": "Apa Fungsi Dari Gardu Induk Listrik?", "id": "Pusat Pengaturan Dan Distribusi Beban Listrik." },
  { "en": "Apa Itu Switchgear Dalam Sistem Tenaga?", "id": "Peralatan Pemutus, Pengontrol, Pelindung Sirkuit Listrik." },
  { "en": "Apa Itu Trafo Toroidal?", "id": "Trafo Dengan Inti Berbentuk Seperti Donat." },
  { "en": "Apa Keuntungan Trafo Toroidal?", "id": "Efisiensi Tinggi Dan Medan Magnet Rendah." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Muatan Bergerak Dalam Medan Magnet." },
  { "en": "Apa Fungsi Jembatan Wheatstone?", "id": "Mengukur Nilai Hambatan Yang Tidak Diketahui." },
  { "en": "Apa Itu Trafo Arus Atau CT (Current Transformer)?", "id": "Trafo Untuk Mengukur Arus Listrik Tinggi." },
  { "en": "Apa Itu Trafo Tegangan Atau PT (Potential Transformer)?", "id": "Trafo Untuk Mengukur Tegangan Listrik Tinggi." },
  { "en": "Apa Itu Topologi Bus Dalam Jaringan?", "id": "Semua Perangkat Terhubung Ke Satu Kabel Utama." },
  { "en": "Apa Itu Topologi Bintang (Star) Dalam Jaringan?", "id": "Semua Perangkat Terhubung Ke Hub Pusat." },
  { "en": "Apa Itu Topologi Cincin (Ring) Dalam Jaringan?", "id": "Perangkat Terhubung Membentuk Lingkaran Tertutup." },
  { "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?", "id": "Tegangan Penyebab Isolator Menjadi Konduktor." },
  { "en": "Apa Itu Arus Konveksi?", "id": "Aliran Muatan Listrik Melalui Cairan Atau Gas." },
  { "en": "Apa Itu Arus Difusi?", "id": "Aliran Muatan Listrik Akibat Perbedaan Konsentrasi." },
  { "en": "Apa Itu Rekombinasi Dalam Semikonduktor?", "id": "Proses Elektron Dan Lubang Saling Menetralkan." },
  { "en": "Apa Itu Waktu Hidup Pembawa Muatan (Carrier Lifetime)?", "id": "Waktu Rata-Rata Sebelum Pembawa Muatan Berekombinasi." },
  { "en": "Apa Itu Efek Hall?", "id": "Timbulnya Tegangan Melintang Akibat Medan Magnet." },
  { "en": "Apa Aplikasi Dari Efek Hall?", "id": "Sensor Medan Magnet, Pengukuran Arus Non-Kontak." },
  { "en": "Apa Itu Dioda Gunn?", "id": "Dioda Untuk Membangkitkan Gelombang Mikro." },
  { "en": "Apa Itu Thyratron?", "id": "Tabung Sakelar Gas Berkecepatan Tinggi." },
  { "en": "Apa Itu Ignitron?", "id": "Penyearah Terkendali Berdaya Sangat Besar." },
  { "en": "Apa Itu Lensa Elektromagnetik?", "id": "Medan Magnet Untuk Memfokuskan Berkas Elektron." },
  { "en": "Di Mana Lensa Elektromagnetik Digunakan?", "id": "Mikroskop Elektron, Tabung Sinar Katoda." },
  { "en": "Apa Kepanjangan Dari CRT (Cathode Ray Tube)?", "id": "Tabung Sinar Katoda." },
  { "en": "Apa Anoda Dan Katoda Pada CRT (Cathode Ray Tube)?", "id": "Katoda Memancarkan, Anoda Mempercepat Elektron." },
  { "en": "Apa Itu Hubungan Delta (Delta Connection)?", "id": "Konfigurasi Tiga Fasa Berbentuk Segitiga." },
  { "en": "Apa Itu Hubungan Bintang (Wye/Star Connection)?", "id": "Konfigurasi Tiga Fasa Dengan Titik Netral." },
  { "en": "Apa Itu Tegangan Fasa-ke-Netral?", "id": "Tegangan Antara Satu Saluran Fasa Dan Netral." },
  { "en": "Apa Itu Tegangan Fasa-ke-Fasa?", "id": "Tegangan Antara Dua Saluran Fasa." },
  { "en": "Apa Itu Ketidakseimbangan Fasa (Phase Imbalance)?", "id": "Kondisi Tegangan Atau Arus Tiga Fasa Berbeda." },
  { "en": "Apa Itu Relai Diferensial?", "id": "Relai Proteksi Berdasarkan Perbedaan Arus." },
  { "en": "Apa Itu Relai Jarak (Distance Relay)?", "id": "Melindungi Saluran Transmisi Berdasarkan Impedansi." },
  { "en": "Apa Itu Lightning Arrester (Penangkal Petir)?", "id": "Melindungi Peralatan Dari Lonjakan Tegangan Petir." },
  { "en": "Apa Itu Isolator Pin (Pin Insulator)?", "id": "Isolator Untuk Jaringan Distribusi Tegangan Rendah." },
  { "en": "Apa Itu Isolator Gantung (Suspension Insulator)?", "id": "Rangkaian Piringan Isolator Untuk Tegangan Tinggi." },
  { "en": "Apa Itu Isolator Pos Saluran (Line Post Insulator)?", "id": "Isolator Kaku Untuk Menopang Konduktor." },
  { "en": "Apa Itu Korona (Corona Discharge)?", "id": "Pelepasan Muatan Listrik Di Sekitar Konduktor." },
  { "en": "Kapan Efek Korona Terjadi?", "id": "Pada Tegangan Sangat Tinggi Di Udara." },
  { "en": "Apa Itu Konverter Cycloconverter?", "id": "Mengubah Frekuensi AC Ke Frekuensi AC Lain." },
  { "en": "Apa Itu Konverter Matriks?", "id": "Konverter AC-AC Langsung Tanpa Penyimpanan Energi." },
  { "en": "Apa Itu Sistem SCADA (Supervisory Control and Data Acquisition)?", "id": "Sistem Kontrol Dan Akuisisi Data Jarak Jauh." },
  { "en": "Apa Itu Error Dalam Sistem Kontrol?", "id": "Perbedaan Antara Nilai Setpoint Dan Aktual." },
  { "en": "Apa Itu Setpoint Dalam Sistem Kontrol?", "id": "Nilai Referensi Yang Diinginkan." },
  { "en": "Apa Itu Aktuator?", "id": "Komponen Yang Menghasilkan Gerakan Fisik." },
  { "en": "Sebutkan Contoh Aktuator Elektrik?", "id": "Motor Listrik, Solenoida, Dan Relay." },
  { "en": "Apa Itu Transien Dalam Rangkaian?", "id": "Respon Sementara Rangkaian Terhadap Perubahan." },
  { "en": "Apa Itu Kondisi Tunak (Steady State)?", "id": "Kondisi Rangkaian Setelah Efek Transien Hilang." },
  { "en": "Apa Itu Zero Crossing Detector?", "id": "Rangkaian Yang Mendeteksi Saat Sinyal Melewati Nol." },
  { "en": "Apa Itu Schmitt Trigger?", "id": "Rangkaian Komparator Dengan Histeresis." },
  { "en": "Apa Fungsi Dari Schmitt Trigger?", "id": "Mengubah Sinyal Berderau Menjadi Sinyal Digital Bersih." },
  { "en": "Apa Itu Rangkaian Monostabil?", "id": "Rangkaian Yang Memiliki Satu Keadaan Stabil." },
  { "en": "Apa Itu Rangkaian Astabil?", "id": "Rangkaian Yang Tidak Memiliki Keadaan Stabil (Osilator)." },
  { "en": "Apa Itu Rangkaian Bistabil?", "id": "Rangkaian Yang Memiliki Dua Keadaan Stabil (Flip-Flop)." },
  { "en": "Apa Itu Celah Pita Energi (Energy Band Gap) Semikonduktor?", "id": "Energi Minimum Melepaskan Elektron Valensi." },
  { "en": "Apa Satuan Dari Celah Pita Energi (Energy Band Gap)?", "id": "Elektronvolt (eV)." },
  { "en": "Apa Itu Dioda Laser?", "id": "Dioda Yang Memancarkan Cahaya Koheren (Laser)." },
  { "en": "Apa Itu Efek Fotokonduktif?", "id": "Peningkatan Konduktivitas Bahan Akibat Cahaya." },
  { "en": "Komponen Apa Yang Memanfaatkan Efek Fotokonduktif?", "id": "LDR (Light Dependent Resistor)." },
  { "en": "Apa Itu Efek Fotovoltaik?", "id": "Timbulnya Tegangan Pada Bahan Akibat Cahaya." },
  { "en": "Komponen Apa Yang Memanfaatkan Efek Fotovoltaik?", "id": "Sel Surya, Dan Fotodioda." },
  { "en": "Apa Itu OLED (Organic Light Emitting Diode)?", "id": "LED Yang Menggunakan Senyawa Organik." },
  { "en": "Apa Itu Generator Termoelektrik TEG (Thermoelectric Generator)?", "id": "Perangkat Pengubah Energi Panas Menjadi Listrik." },
  { "en": "Apa Itu Root Locus Dalam Teori Kontrol?", "id": "Grafik Posisi Kutub Loop Tertutup." },
  { "en": "Apa Itu Bode Plot Dalam Teori Kontrol?", "id": "Grafik Respon Frekuensi Suatu Sistem." },
  { "en": "Apa Itu Deadband Dalam Sistem Kontrol?", "id": "Rentang Input Tanpa Menghasilkan Respon." },
  { "en": "Apa Itu Rangkaian Clamper?", "id": "Menggeser Level DC Suatu Sinyal AC." },
  { "en": "Apa Itu Rangkaian Clipper (Limiter)?", "id": "Memotong Sinyal Di Atas Level Tertentu." },
  { "en": "Apa Itu Dioda Freewheeling?", "id": "Nama Lain Untuk Dioda Flyback." },
  { "en": "Apa Itu TDM (Time-Division Multiplexing)?", "id": "Berbagi Saluran Komunikasi Berdasarkan Waktu." },
  { "en": "Apa Itu FDM (Frequency-Division Multiplexing)?", "id": "Berbagi Saluran Komunikasi Berdasarkan Frekuensi." },
  { "en": "Apa Itu Deteksi Dan Koreksi Error?", "id": "Teknik Untuk Memastikan Integritas Data Digital." },
  { "en": "Apa Itu Kode Hamming?", "id": "Salah Satu Jenis Kode Koreksi Error." },
  { "en": "Apa Itu Siklus Kerja (Duty Cycle) Relay?", "id": "Persentase Waktu Relay Dalam Keadaan Aktif." },
  { "en": "Apa Itu Magnetostriksi?", "id": "Perubahan Dimensi Material Akibat Medan Magnet." },
  { "en": "Apa Itu Fluks Magnetik (Magnetic Flux)?", "id": "Ukuran Total Medan Magnet Melalui Suatu Luas." },
  { "en": "Apa Satuan Dari Fluks Magnetik?", "id": "Weber (Wb)." },
  { "en": "Apa Itu Kerapatan Fluks Magnetik (Magnetic Flux Density)?", "id": "Kekuatan Medan Magnet Per Satuan Luas." },
  { "en": "Apa Satuan Kerapatan Fluks Magnetik?", "id": "Tesla (T)." },
  { "en": "Apa Itu Kuat Medan Magnet (Magnetic Field Strength)?", "id": "Intensitas Medan Magnet Yang Dihasilkan Arus." },
  { "en": "Apa Satuan Kuat Medan Magnet?", "id": "Ampere Per Meter (A/m)." },
  { "en": "Apa Itu Kurva Histeresis Magnetik?", "id": "Grafik Hubungan Antara Kerapatan Fluks, Kuat Medan." },
  { "en": "Apa Itu Remanensi (Retentivity) Magnetik?", "id": "Sisa Magnetisasi Setelah Medan Dihilangkan." },
  { "en": "Apa Itu Fasor (Phasor) Dalam Analisis Rangkaian?", "id": "Vektor Kompleks Representasi Sinyal Sinusoidal." },
  { "en": "Apa Itu Admitansi (Admittance)?", "id": "Kebalikan Dari Impedansi Rangkaian." },
  { "en": "Apa Satuan Dari Admitansi?", "id": "Siemens (S)." },
  { "en": "Apa Itu Konduktansi (Conductance)?", "id": "Bagian Riil Dari Admitansi." },
  { "en": "Apa Itu Suseptansi (Susceptance)?", "id": "Bagian Imajiner Dari Admitansi." },
  { "en": "Apa Itu Segitiga Daya (Power Triangle)?", "id": "Hubungan Geometris Antara Jenis Daya Listrik." },
  { "en": "Apa Kepanjangan Dari K-Map (Karnaugh Map)?", "id": "Peta Karnaugh." },
  { "en": "Apa Fungsi Utama K-Map (Karnaugh Map)?", "id": "Menyederhanakan Ekspresi Logika Boolean Secara Grafis." },
  { "en": "Apa Itu Kondisi Don't Care Dalam K-Map?", "id": "Kombinasi Input Yang Tidak Pernah Terjadi." },
  { "en": "Apa Itu Race Condition Dalam Sirkuit Digital?", "id": "Kondisi Output Tergantung Urutan Sinyal Tiba." },
  { "en": "Apa Itu Rangkaian Logika Sinkron?", "id": "Operasi Disinkronkan Oleh Sinyal Clock Tunggal." },
  { "en": "Apa Itu Rangkaian Logika Asinkron?", "id": "Operasi Bergantung Pada Perubahan Sinyal Input." },
  { "en": "Apa Itu Watchdog Timer Dalam Mikrokontroler?", "id": "Timer Pencegah Kegagalan Perangkat Lunak (Hang)." },
  { "en": "Apa Itu Interupsi Atau IRQ (Interrupt Request)?", "id": "Sinyal Yang Menghentikan Prosesor Untuk Tugas Prioritas." },
  { "en": "Apa Kepanjangan Dari GPIO (General-Purpose Input/Output)?", "id": "Input/Output Tujuan Umum." },
  { "en": "Apa Fungsi Pin GPIO (General-Purpose Input/Output)?", "id": "Pin Digital Konfigurasi Sebagai Input/Output." },
  { "en": "Apa Itu Resolusi ADC (Analog-to-Digital Converter)?", "id": "Jumlah Bit Representasi Sinyal Analog." },
  { "en": "Semakin Tinggi Resolusi ADC (Analog-to-Digital Converter), Maka Hasilnya?", "id": "Semakin Akurat Dan Presisi." },
  { "en": "Apa Itu Amplifier Instrumentasi (Instrumentation Amplifier)?", "id": "Penguat Diferensial Dengan Input Impedansi Tinggi." },
  { "en": "Apa Perbedaan Utama Op-Amp Dan In-Amp?", "id": "In-Amp Diatur Penguatannya Satu Resistor." },
  { "en": "Apa Itu Kekuatan Dielektrik (Dielectric Strength)?", "id": "Kekuatan Maksimum Medan Listrik Isolator." },
  { "en": "Apa Itu Koefisien Suhu Hambatan?", "id": "Perubahan Resistansi Material Per Derajat Suhu." },
  { "en": "Apa Itu Suhu Curie (Curie Temperature)?", "id": "Suhu Saat Material Magnetik Kehilangan Magnetnya." },
  { "en": "Apa Itu Analisis Aliran Beban (Load Flow)?", "id": "Analisis Aliran Daya Listrik Dalam Sistem." },
  { "en": "Apa Itu Arus Gangguan (Fault Current)?", "id": "Arus Sangat Tinggi Saat Terjadi Hubung Singkat." },
  { "en": "Apa Itu Proteksi Islanding?", "id": "Memutuskan Pembangkit Dari Jaringan Saat Gangguan." },
  { "en": "Apa Itu Komunikasi Simplex?", "id": "Komunikasi Satu Arah Saja." },
  { "en": "Apa Itu Komunikasi Half-Duplex?", "id": "Komunikasi Dua Arah Secara Bergantian." },
  { "en": "Apa Itu Komunikasi Full-Duplex?", "id": "Komunikasi Dua Arah Secara Bersamaan." },
  { "en": "Sebutkan Contoh Perangkat Komunikasi Half-Duplex?", "id": "Walkie-Talkie." },
  { "en": "Sebutkan Contoh Perangkat Komunikasi Full-Duplex?", "id": "Telepon." },
  { "en": "Apa Itu Kelas Isolasi I Pada Peralatan?", "id": "Peralatan Dengan Koneksi Wajib Ke Ground." },
  { "en": "Apa Itu Kelas Isolasi II Pada Peralatan?", "id": "Peralatan Dengan Isolasi Ganda, Tanpa Ground." },
  { "en": "Apa Kepanjangan Dari IP Rating (Ingress Protection)?", "id": "Peringkat Proteksi Masuknya Benda Asing." },
  { "en": "Apa Arti Angka Pertama Pada IP Rating?", "id": "Proteksi Terhadap Benda Padat (Debu)." },
  { "en": "Apa Arti Angka Kedua Pada IP Rating?", "id": "Proteksi Terhadap Benda Cair (Air)." },
  { "en": "Apa Kepanjangan Dari NEMA (National Electrical Manufacturers Association)?", "id": "Asosiasi Produsen Listrik Nasional." },
  { "en": "Apa Fungsi Rating NEMA (National Electrical Manufacturers Association)?", "id": "Standar Keamanan Untuk Enklosur Peralatan Listrik." },
  { "en": "Apa Itu Noise Figure?", "id": "Ukuran Penurunan SNR Akibat Komponen Elektronik." },
  { "en": "Apa Itu Phase-Locked Loop (PLL)?", "id": "Rangkaian Kontrol Penghasil Sinyal Terkunci Fasa." },
  { "en": "Apa Aplikasi Dari PLL (Phase-Locked Loop)?", "id": "Sintesis Frekuensi, Demodulasi, Pemulihan Clock." },
  { "en": "Apa Itu Voltage-Controlled Oscillator (VCO)?", "id": "Osilator Yang Frekuensinya Dikontrol Oleh Tegangan." },
  { "en": "Apa Itu Prescaler Dalam Elektronika?", "id": "Rangkaian Pembagi Frekuensi Dengan Rasio Tetap." },
  { "en": "Apa Itu Logika Tri-State?", "id": "Logika Digital (Tinggi, Rendah, Impedansi-Tinggi)." },
  { "en": "Apa Manfaat Logika Tri-State?", "id": "Memungkinkan Banyak Perangkat Berbagi Bus Data." },
  { "en": "Apa Itu Metastability Dalam Sistem Digital?", "id": "Keadaan Tidak Stabil Antara Logika 0 Dan 1." },
  { "en": "Apa Itu Kapasitor Bypass (Decoupling Capacitor)?", "id": "Menyaring Derau Frekuensi Tinggi Dari Catu Daya." },
  { "en": "Di Mana Kapasitor Bypass Biasanya Ditempatkan?", "id": "Sangat Dekat Dengan Pin Daya IC." },
  { "en": "Apa Itu Kapasitor Bulk?", "id": "Kapasitor Besar Penstabil Tegangan Catu Daya." },
  { "en": "Apa Itu Topologi Cuk Converter?", "id": "Konverter DC-DC Dengan Output Tegangan Negatif." },
  { "en": "Apa Itu Resistor Bleeder?", "id": "Melepaskan Muatan Sisa Pada Kapasitor." },
  { "en": "Apa Itu Induktansi Bocor (Leakage Inductance)?", "id": "Induktansi Akibat Fluks Magnet Yang Tidak Terhubung." },
  { "en": "Apa Itu Arus Magnetisasi (Magnetizing Current)?", "id": "Arus Untuk Menciptakan Fluks Magnet." },
  { "en": "Apa Itu Saturasi Inti Transformator?", "id": "Kondisi Inti Tidak Dapat Menyimpan Fluks Magnet." },
  { "en": "Apa Akibat Saturasi Inti Transformator?", "id": "Distorsi Gelombang, Arus Meningkat Tajam." },
  { "en": "Apa Itu Surge Protector (Penangkal Lonjakan)?", "id": "Melindungi Peralatan Dari Lonjakan Tegangan Sesaat." },
  { "en": "Apa Itu Metal Oxide Varistor (MOV)?", "id": "Komponen Utama Dalam Kebanyakan Surge Protector." },
  { "en": "Apa Itu Gas Discharge Tube (GDT)?", "id": "Komponen Pelindung Lonjakan Tegangan Berdaya Tinggi." },
  { "en": "Apa Itu Sistem UPS (Uninterruptible Power Supply) Online?", "id": "Selalu Memberi Daya Melalui Inverter." },
  { "en": "Apa Itu Sistem UPS (Uninterruptible Power Supply) Offline?", "id": "Beralih Ke Baterai Saat Listrik Padam." },
  { "en": "Apa Itu PFC (Power Factor Correction) Aktif?", "id": "Menggunakan Komponen Elektronik Aktif Memperbaiki Faktor Daya." },
  { "en": "Apa Itu PFC (Power Factor Correction) Pasif?", "id": "Menggunakan Kapasitor Atau Induktor Memperbaiki Faktor Daya." },
  { "en": "Apa Itu Skin Depth?", "id": "Ukuran Seberapa Jauh Arus AC Menembus Konduktor." },
  { "en": "Apa Itu Proximity Effect?", "id": "Arus Tidak Merata Akibat Konduktor Berdekatan." },
  { "en": "Apa Itu Litz Wire?", "id": "Kawat Dengan Banyak Untaian Terisolasi." },
  { "en": "Apa Tujuan Menggunakan Litz Wire?", "id": "Mengurangi Skin Effect Dan Proximity Effect." },
  { "en": "Apa Itu Isolasi Galvani (Galvanic Isolation)?", "id": "Mengisolasi Rangkaian Tanpa Koneksi Konduktif Langsung." },
  { "en": "Bagaimana Cara Mencapai Isolasi Galvani?", "id": "Menggunakan Trafo, Optocoupler, Atau Kapasitor." },
  { "en": "Apa Itu Common-Mode Choke?", "id": "Induktor Untuk Menekan Derau Common-Mode." },
  { "en": "Apa Itu Derau Common-Mode?", "id": "Derau Yang Sama Pada Kedua Jalur Sinyal." },
  { "en": "Apa Itu Derau Differential-Mode?", "id": "Derau Berlawanan Antara Dua Jalur Sinyal." },
  { "en": "Apa Itu Amplifier Diferensial?", "id": "Menguatkan Selisih Tegangan Antara Dua Input." },
  { "en": "Apa Itu Virtual Ground Pada Op-Amp (Operational Amplifier)?", "id": "Titik Tegangan Nol Tanpa Terhubung Ground." },
  { "en": "Apa Itu Slew-Induced Distortion (SID)?", "id": "Distorsi Akibat Sinyal Input Berubah Cepat." },
  { "en": "Apa Itu Unity-Gain Bandwidth?", "id": "Frekuensi Saat Penguatan Op-Amp Menjadi Satu." },
  { "en": "Apa Itu Voltage Follower (Buffer)?", "id": "Rangkaian Op-Amp Dengan Penguatan Satu." },
  { "en": "Apa Fungsi Dari Voltage Follower (Buffer)?", "id": "Sebagai Penyangga Impedansi, Mencegah Pembebanan." },
  { "en": "Apa Itu Komparator (Comparator)?", "id": "Rangkaian Yang Membandingkan Dua Tegangan Input." },
  { "en": "Apa Itu Umpan Balik Negatif (Negative Feedback)?", "id": "Mengurangi Penguatan, Meningkatkan Stabilitas Rangkaian." },
  { "en": "Apa Itu Umpan Balik Positif (Positive Feedback)?", "id": "Meningkatkan Penguatan, Dapat Menyebabkan Osilasi." },
  { "en": "Apa Itu Kriteria Barkhausen?", "id": "Syarat Agar Sebuah Rangkaian Elektronik Berosilasi." },
  { "en": "Apa Itu Emisi Termionik (Thermionic Emission)?", "id": "Emisi Elektron Dari Permukaan Logam Panas." },
  { "en": "Komponen Apa Berdasarkan Emisi Termionik?", "id": "Tabung Vakum (Vaccum Tube)." },
  { "en": "Apa Itu Magnetron?", "id": "Tabung Vakum Pembangkit Gelombang Mikro Berdaya Tinggi." },
  { "en": "Di Mana Magnetron Sering Digunakan?", "id": "Oven Microwave Dan Sistem Radar." },
  { "en": "Apa Itu Klystron?", "id": "Tabung Vakum Penguat Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Traveling-Wave Tube (TWT)?", "id": "Tabung Vakum Penguat Gelombang Mikro Broadband." },
  { "en": "Apa Itu Crosspoint Switch?", "id": "Matriks Sakelar Penghubung Input Ke Output." },
  { "en": "Apa Itu Dioda Efek Medan (Field-Effect Diode)?", "id": "JFET Yang Dikonfigurasi Sebagai Dioda." },
  { "en": "Apa Itu Konduktansi Kulit (Skin Conductance)?", "id": "Respon Listrik Kulit Terhadap Stimulus Emosional." },
  { "en": "Apa Itu Margin Fasa (Phase Margin)?", "id": "Ukuran Stabilitas Sistem Kontrol Loop Tertutup." },
  { "en": "Apa Itu Margin Penguatan (Gain Margin)?", "id": "Ukuran Lain Stabilitas Sistem Kontrol Loop Tertutup." },
  { "en": "Apa Itu Kesalahan Kuantisasi (Quantization Error)?", "id": "Error Akibat Pembulatan Sinyal Analog Ke Digital." },
  { "en": "Apa Itu Laju Pencuplikan (Sampling Rate)?", "id": "Seberapa Sering Sinyal Analog Diukur Per Detik." },
  { "en": "Apa Itu Teorema Nyquist-Shannon?", "id": "Laju Pencuplikan Harus Dua Kali Frekuensi Maksimum." },
  { "en": "Apa Fungsi Filter Anti-Aliasing?", "id": "Mencegah Distorsi Aliasing Sebelum Proses Sampling." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Sigma-Delta?", "id": "Konverter Resolusi Tinggi Dengan Teknik Oversampling." },
  { "en": "Apa Kepanjangan Dari LUT (Look-Up Table) Dalam FPGA?", "id": "Tabel Pencarian." },
  { "en": "Apa Fungsi LUT (Look-Up Table) Dalam FPGA?", "id": "Mengimplementasikan Fungsi Logika Kombinasional." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Menggunakan Memori Tunggal Untuk Instruksi Dan Data." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Menggunakan Memori Terpisah Untuk Instruksi Dan Data." },
  { "en": "Apa Kepanjangan Dari RISC (Reduced Instruction Set Computer)?", "id": "Komputer Set Instruksi Yang Disederhanakan." },
  { "en": "Apa Kepanjangan Dari CISC (Complex Instruction Set Computer)?", "id": "Komputer Set Instruksi Kompleks." },
  { "en": "Apa Fungsi Rangkaian Gate Driver?", "id": "Menguatkan Sinyal Pengemudi Gerbang Transistor Daya." },
  { "en": "Apa Itu Soft Switching Dalam Power Electronics?", "id": "Teknik Switching Saat Tegangan Atau Arus Nol." },
  { "en": "Apa Keuntungan Dari Soft Switching?", "id": "Mengurangi Kerugian Daya Dan EMI." },
  { "en": "Apa Itu Back EMF (Electromotive Force) Pada Motor?", "id": "Tegangan Yang Dihasilkan Motor Saat Berputar." },
  { "en": "Apa Itu Microstepping Pada Motor Stepper?", "id": "Membagi Langkah Penuh Menjadi Langkah Lebih Kecil." },
  { "en": "Apa Keuntungan Dari Microstepping?", "id": "Gerakan Lebih Halus, Mengurangi Resonansi." },
  { "en": "Apa Itu Kontrol V/f Untuk Motor Induksi?", "id": "Menjaga Rasio Tegangan Terhadap Frekuensi Tetap." },
  { "en": "Apa Kepanjangan Dari RF (Radio Frequency)?", "id": "Frekuensi Radio." },
  { "en": "Berapa Rentang Umum Frekuensi RF (Radio Frequency)?", "id": "3 KHz Hingga 300 GHz." },
  { "en": "Apa Itu S-parameters (Scattering Parameters)?", "id": "Parameter Karakterisasi Jaringan RF Frekuensi Tinggi." },
  { "en": "Apa Fungsi Jaringan Penyesuai Impedansi (Impedance Matching)?", "id": "Memaksimalkan Transfer Daya Antara Sumber, Beban." },
  { "en": "Apa Kepanjangan Dari MEMS (Micro-Electro-Mechanical Systems)?", "id": "Sistem Mikro-Elektro-Mekanis." },
  { "en": "Sebutkan Contoh Perangkat MEMS (Micro-Electro-Mechanical Systems)?", "id": "Akselerometer, Giroskop, Mikrofon Di Ponsel." },
  { "en": "Apa Itu Penandaan CE (Conformité Européenne)?", "id": "Tanda Produk Memenuhi Standar Keselamatan Uni Eropa." },
  { "en": "Apa Kepanjangan Dari UL (Underwriters Laboratories)?", "id": "Laboratorium Penjamin Emisi." },
  { "en": "Apa Arti Tanda UL (Underwriters Laboratories) Listing?", "id": "Produk Telah Diuji Memenuhi Standar Keselamatan UL." },
  { "en": "Apa Kepanjangan Dari RoHS (Restriction of Hazardous Substances)?", "id": "Pembatasan Zat Berbahaya." },
  { "en": "Apa Tujuan Direktif RoHS (Restriction of Hazardous Substances)?", "id": "Membatasi Penggunaan Material Berbahaya Dalam Elektronik." },
  { "en": "Apa Kepanjangan Dari Baterai Li-ion?", "id": "Baterai Lithium-Ion." },
  { "en": "Apa Kepanjangan Dari Baterai LiPo?", "id": "Baterai Lithium-Polymer." },
  { "en": "Apa Kepanjangan Dari Baterai NiMH?", "id": "Baterai Nickel-Metal Hydride." },
  { "en": "Apa Kepanjangan Dari Baterai NiCd?", "id": "Baterai Nickel-Cadmium." },
  { "en": "Apa Kepanjangan Dari BMS (Battery Management System)?", "id": "Sistem Manajemen Baterai." },
  { "en": "Apa Fungsi BMS (Battery Management System)?", "id": "Melindungi Baterai Dari Pengisian Berlebih." },
  { "en": "Apa Kepanjangan Dari EMC (Electromagnetic Compatibility)?", "id": "Kompatibilitas Elektromagnetik." },
  { "en": "Apa Itu Emisi Teradiasi (Radiated Emissions)?", "id": "Gangguan EMI (Electromagnetic Interference) Melalui Udara." },
  { "en": "Apa Itu Emisi Terkonduksi (Conducted Emissions)?", "id": "Gangguan EMI (Electromagnetic Interference) Melalui Kabel." },
  { "en": "Apa Itu Imunitas (Susceptibility) Elektromagnetik?", "id": "Kemampuan Perangkat Beroperasi Normal Di Lingkungan EMI." },
  { "en": "Apa Itu Ground Loop?", "id": "Arus Tidak Diinginkan Antara Dua Titik Ground." },
  { "en": "Bagaimana Cara Mengatasi Ground Loop?", "id": "Menggunakan Titik Ground Tunggal (Star Grounding)." },
  { "en": "Apa Itu Giroskop (Gyroscope)?", "id": "Sensor Pengukur Kecepatan Atau Orientasi Sudut." },
  { "en": "Apa Itu Magnetometer?", "id": "Sensor Pengukur Kekuatan Medan Magnet." },
  { "en": "Apa Itu Sensor Tekanan (Pressure Sensor)?", "id": "Mengubah Tekanan Menjadi Sinyal Listrik." },
  { "en": "Apa Itu Load Cell?", "id": "Sensor Untuk Mengukur Gaya Atau Berat." },
  { "en": "Apa Itu Rotary Encoder?", "id": "Sensor Pengukur Posisi Sudut Suatu Poros." },
  { "en": "Apa Beda Rotary Encoder Absolut Dan Inkremental?", "id": "Absolut Memberi Posisi, Inkremental Memberi Pergerakan." },
  { "en": "Apa Itu Linear Encoder?", "id": "Sensor Pengukur Posisi Pada Gerakan Lurus." },
  { "en": "Apa Itu Sakelar Batas (Limit Switch)?", "id": "Sakelar Aktif Saat Objek Mencapai Posisi." },
  { "en": "Apa Itu Sakelar Reed (Reed Switch)?", "id": "Sakelar Yang Diaktifkan Oleh Medan Magnet." },
  { "en": "Apa Itu Latch-Up Dalam IC (Integrated Circuit) CMOS?", "id": "Kondisi Hubung Singkat Internal Akibat Struktur Thyristor." },
  { "en": "Apa Itu Hot-Swapping?", "id": "Menghubungkan Atau Melepas Perangkat Tanpa Mematikan Daya." },
  { "en": "Apa Itu Power Sequencing?", "id": "Urutan Menghidupkan Beberapa Jalur Catu Daya." },
  { "en": "Apa Itu Transformasi Hilbert?", "id": "Pergeseran Fasa -90 Derajat Untuk Semua Frekuensi." },
  { "en": "Apa Itu Sinyal In-phase Dan Quadrature (I/Q)?", "id": "Dua Sinyal Dengan Perbedaan Fasa 90 Derajat." },
  { "en": "Apa Aplikasi Sinyal I/Q (In-phase Dan Quadrature)?", "id": "Dalam Sistem Komunikasi Radio Digital Modern." },
  { "en": "Apa Itu Mixer Dalam Elektronika Frekuensi Radio?", "id": "Mengalikan Dua Sinyal Untuk Menggeser Frekuensi." },
  { "en": "Apa Itu Heterodyning?", "id": "Proses Pencampuran Sinyal Untuk Menghasilkan Frekuensi Baru." },
  { "en": "Apa Itu Frekuensi Antara IF (Intermediate Frequency)?", "id": "Frekuensi Hasil Konversi Turun Dalam Penerima Radio." },
  { "en": "Apa Itu Penerima Superheterodyne?", "id": "Penerima Radio Yang Menggunakan Prinsip Heterodyning." },
  { "en": "Apa Itu Automatic Gain Control (AGC)?", "id": "Rangkaian Penstabil Amplitudo Output Secara Otomatis." },
  { "en": "Apa Itu Teorema Shannon-Hartley?", "id": "Menentukan Kapasitas Maksimum Saluran Komunikasi." },
  { "en": "Apa Itu Bit Error Rate (BER)?", "id": "Ukuran Jumlah Bit Error Dalam Transmisi Data." },
  { "en": "Apa Itu Forward Error Correction (FEC)?", "id": "Menambahkan Data Redundan Untuk Memperbaiki Error." },
  { "en": "Apa Itu Interleaving Dalam Komunikasi Digital?", "id": "Mengubah Urutan Data Melawan Burst Error." },
  { "en": "Apa Itu Kode Konvolusional?", "id": "Jenis Kode Koreksi Error Dengan Memori." },
  { "en": "Apa Itu Diagram Konstelasi?", "id": "Representasi Sinyal Modulasi Digital Bidang Kompleks." },
  { "en": "Apa Kepanjangan Dari QAM (Quadrature Amplitude Modulation)?", "id": "Modulasi Amplitudo Kuadratur." },
  { "en": "Apa Kepanjangan Dari PSK (Phase-Shift Keying)?", "id": "Pengiriman Kunci Pergeseran Fasa." },
  { "en": "Apa Itu OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Teknik Modulasi Digital Kecepatan Tinggi." },
  { "en": "Di Mana OFDM (Orthogonal Frequency-Division Multiplexing) Digunakan?", "id": "Wi-Fi, 4G/5G, Dan Siaran TV Digital." },
  { "en": "Apa Itu Amplifier Operasional Umpan Arus (Current-Feedback)?", "id": "Jenis Op-Amp Dengan Bandwidth Sangat Lebar." },
  { "en": "Apa Itu Amplifier Logaritmik?", "id": "Amplifier Dengan Output Proporsional Logaritma Input." },
  { "en": "Apa Itu Multiplier Analog?", "id": "Rangkaian Penghasil Output Perkalian Dua Sinyal." },
  { "en": "Apa Itu Rangkaian Sample-and-Hold?", "id": "Mencuplik Tegangan Input Dan Menahannya Tetap." },
  { "en": "Apa Itu Charge Pump?", "id": "Jenis Konverter DC-DC Penaik Tegangan." },
  { "en": "Apa Itu Low-Dropout Regulator (LDO)?", "id": "Regulator Tegangan Linear Beda Tegangan Rendah." },
  { "en": "Apa Itu Soft-Start Pada Catu Daya?", "id": "Menaikkan Tegangan Output Perlahan Saat Dinyalakan." },
  { "en": "Apa Fungsi Dari Soft-Start?", "id": "Membatasi Arus Mula (Inrush Current)." },
  { "en": "Apa Itu Zero-Voltage Switching (ZVS)?", "id": "Soft-Switching Saat Tegangan Melintasi Sakelar Nol." },
  { "en": "Apa Itu Zero-Current Switching (ZCS)?", "id": "Soft-Switching Saat Arus Melalui Sakelar Nol." },
  { "en": "Apa Itu Konverter Resonan?", "id": "Konverter Switching Menggunakan Rangkaian Resonansi LC." },
  { "en": "Apa Itu Twisted Nematic (TN) Display?", "id": "Jenis Teknologi Layar LCD Yang Umum." },
  { "en": "Apa Itu In-Plane Switching (IPS) Display?", "id": "Teknologi Layar LCD Sudut Pandang Lebar." },
  { "en": "Apa Itu Active Matrix Display?", "id": "Setiap Piksel Dikontrol Oleh Transistor Aktif (TFT)." },
  { "en": "Apa Itu Passive Matrix Display?", "id": "Piksel Dikelola Dalam Grid Baris Dan Kolom." },
  { "en": "Apa Itu Plasma Display Panel (PDP)?", "id": "Layar Yang Menggunakan Sel Plasma Kecil." },
  { "en": "Apa Itu Surface Mount Technology (SMT)?", "id": "Metode Pemasangan Komponen Di Permukaan PCB." },
  { "en": "Apa Itu Through-Hole Technology?", "id": "Metode Pemasangan Komponen Melalui Lubang PCB." },
  { "en": "Apa Keuntungan SMT (Surface Mount Technology)?", "id": "Ukuran Lebih Kecil, Kepadatan Komponen Tinggi." },
  { "en": "Apa Itu Reflow Soldering?", "id": "Proses Solder Untuk Komponen SMT." },
  { "en": "Apa Itu Wave Soldering?", "id": "Proses Solder Untuk Komponen Through-Hole." },
  { "en": "Apa Itu Pasta Solder (Solder Paste)?", "id": "Campuran Timah Dan Fluks Untuk SMT." },
  { "en": "Apa Itu Via-in-Pad?", "id": "Desain PCB Dengan Via Langsung Di Landasan Solder." },
  { "en": "Apa Itu Pogo Pin?", "id": "Konektor Berpegas Untuk Pengujian Elektronik." },
  { "en": "Apa Itu Flying Probe Test?", "id": "Metode Pengujian PCB Tanpa Fixture Khusus." },
  { "en": "Apa Itu In-Circuit Test (ICT)?", "id": "Pengujian PCB Untuk Memeriksa Setiap Komponen." },
  { "en": "Apa Itu Functional Circuit Test (FCT)?", "id": "Pengujian Fungsionalitas Akhir Dari Papan Sirkuit." },
  { "en": "Apa Kepanjangan Dari JTAG (Joint Test Action Group)?", "id": "Grup Aksi Pengujian Gabungan." },
  { "en": "Apa Itu Boundary Scan?", "id": "Metode Pengujian Menggunakan Antarmuka JTAG." },
  { "en": "Apa Itu Analisis Simpul (Nodal Analysis)?", "id": "Metode Analisis Rangkaian Berdasarkan Hukum Arus Kirchhoff." },
  { "en": "Apa Itu Analisis Mesh (Mesh Analysis)?", "id": "Metode Analisis Rangkaian Berdasarkan Hukum Tegangan Kirchhoff." },
  { "en": "Apa Inti Teorema Transfer Daya Maksimum?", "id": "Beban Menerima Daya Maksimal Jika Impedansinya Sesuai." },
  { "en": "Apa Perbedaan Filter Aktif Dan Pasif?", "id": "Filter Aktif Menggunakan Komponen Aktif (Op-Amp)." },
  { "en": "Apa Yang Dimaksud Dengan Orde Filter?", "id": "Menentukan Tingkat Kemiringan Kurva Respon Frekuensi." },
  { "en": "Sebutkan Tipe Respon Filter Yang Umum?", "id": "Butterworth, Chebyshev, Dan Bessel." },
  { "en": "Apa Karakteristik Respon Filter Butterworth?", "id": "Respon Paling Datar Di Passband (Maximally Flat)." },
  { "en": "Apa Karakteristik Respon Filter Chebyshev?", "id": "Kemiringan Tajam Dengan Riak (Ripple) Di Passband." },
  { "en": "Apa Itu Osilator Jembatan Wien (Wien Bridge)?", "id": "Osilator Penghasil Gelombang Sinus Distorsi Rendah." },
  { "en": "Apa Ciri Khas Osilator Colpitts?", "id": "Menggunakan Pembagi Tegangan Kapasitif Di Rangkaian Tank." },
  { "en": "Apa Ciri Khas Osilator Hartley?", "id": "Menggunakan Pembagi Tegangan Induktif Di Rangkaian Tank." },
  { "en": "Apa Itu Jitter Dalam Sinyal Digital?", "id": "Deviasi Waktu Tepi Sinyal Dari Posisi Idealnya." },
  { "en": "Apa Itu Skew Dalam Sinyal Digital?", "id": "Perbedaan Waktu Tiba Antara Dua Sinyal Terkait." },
  { "en": "Apa Itu Diagram Mata (Eye Diagram)?", "id": "Tampilan Osiloskop Untuk Menganalisis Kualitas Sinyal Digital." },
  { "en": "Apa Itu Sistem Per-Unit Dalam Analisis Daya?", "id": "Normalisasi Besaran Listrik Terhadap Nilai Dasar." },
  { "en": "Apa Kepanjangan Dari FACTS (Flexible AC Transmission Systems)?", "id": "Sistem Transmisi AC (Alternating Current) Fleksibel." },
  { "en": "Apa Tujuan Sistem FACTS (Flexible AC Transmission Systems)?", "id": "Meningkatkan Kontrol Dan Kapasitas Transfer Daya." },
  { "en": "Apa Itu Stabilitas Transien Sistem Tenaga?", "id": "Kemampuan Sistem Stabil Setelah Gangguan Besar." },
  { "en": "Apa Itu Pasangan Darlington (Darlington Pair)?", "id": "Konfigurasi Dua Transistor Bipolar Penguatan Tinggi." },
  { "en": "Apa Keuntungan Utama Pasangan Darlington?", "id": "Penguatan Arus (Beta) Sangat Tinggi." },
  { "en": "Apa Itu Dioda IMPATT?", "id": "Dioda Pembangkit Gelombang Mikro Berbasis Efek Longsoran." },
  { "en": "Apa Itu Berkas Gerber (Gerber Files)?", "id": "Format Berkas Standar Untuk Manufaktur PCB." },
  { "en": "Apa Kepanjangan Dari BOM (Bill of Materials)?", "id": "Daftar Material." },
  { "en": "Apa Isi Dari BOM (Bill of Materials)?", "id": "Daftar Semua Komponen Untuk Merakit Papan Sirkuit." },
  { "en": "Apa Itu Solderabilitas (Solderability)?", "id": "Kemudahan Suatu Permukaan Logam Untuk Disolder." },
  { "en": "Apa Itu Lapisan Konformal (Conformal Coating)?", "id": "Lapisan Pelindung Tipis Pada Papan Sirkuit Elektronik." },
  { "en": "Apa Fungsi Lapisan Konformal (Conformal Coating)?", "id": "Melindungi Sirkuit Dari Kelembaban, Debu, Kimia." },
  { "en": "Apa Itu Daerah Medan Dekat (Near Field) Antena?", "id": "Daerah Dekat Antena Di Mana Medan Reaktif Dominan." },
  { "en": "Apa Itu Daerah Medan Jauh (Far Field) Antena?", "id": "Daerah Jauh Di Mana Gelombang Elektromagnetik Terbentuk." },
  { "en": "Apa Itu Polarisasi Gelombang Elektromagnetik?", "id": "Orientasi Osilasi Medan Listrik Gelombang Radio." },
  { "en": "Sebutkan Jenis Polarisasi Antena?", "id": "Linear (Vertikal, Horizontal), Dan Sirkular." },
  { "en": "Apa Itu Propagasi Gelombang Tanah (Ground Wave)?", "id": "Gelombang Radio Yang Merambat Mengikuti Permukaan Bumi." },
  { "en": "Apa Itu Propagasi Gelombang Langit (Skywave)?", "id": "Gelombang Radio Yang Dipantulkan Kembali Oleh Ionosfer." },
  { "en": "Apa Kepanjangan Dari CAN (Controller Area Network) Bus?", "id": "Jaringan Area Pengontrol." },
  { "en": "Di Mana CAN (Controller Area Network) Bus Umum Digunakan?", "id": "Sistem Elektronik Otomotif Dan Industri." },
  { "en": "Apa Kepanjangan Dari LIN (Local Interconnect Network) Bus?", "id": "Jaringan Interkoneksi Lokal." },
  { "en": "Kapan LIN (Local Interconnect Network) Bus Digunakan?", "id": "Untuk Komunikasi Biaya Rendah Dalam Kendaraan." },
  { "en": "Apa Itu Lapisan Fisik Ethernet 100BASE-T?", "id": "Standar Ethernet Cepat (100 Mbps) Melalui Kabel Tembaga." },
  { "en": "Apa Itu Teorema Millman?", "id": "Menyederhanakan Rangkaian Dengan Banyak Sumber Tegangan Paralel." },
  { "en": "Apa Itu Konduktor Tembaga Annealed?", "id": "Tembaga Yang Dilunakkan Untuk Meningkatkan Fleksibilitas." },
  { "en": "Apa Itu Konduktor Baja Berlapis Aluminium (ACS)?", "id": "Konduktor Baja Berlapis Aluminium Untuk Kekuatan Tinggi." },
  { "en": "Apa Itu Proteksi Arus Lebih (Overcurrent Protection)?", "id": "Proteksi Terhadap Arus Melebihi Batas Aman." },
  { "en": "Apa Itu Proteksi Tegangan Rendah (Undervoltage Protection)?", "id": "Proteksi Terhadap Kondisi Tegangan Di Bawah Normal." },
  { "en": "Apa Itu Proteksi Tegangan Lebih (Overvoltage Protection)?", "id": "Proteksi Terhadap Kondisi Tegangan Di Atas Normal." },
  { "en": "Apa Itu Solid State Relay (SSR)?", "id": "Relay Tanpa Bagian Bergerak, Menggunakan Semikonduktor." },
  { "en": "Apa Keuntungan SSR (Solid State Relay) Dibanding Relay Elektromekanis?", "id": "Kecepatan Lebih Tinggi, Umur Lebih Panjang." },
  { "en": "Apa Itu Zero-Crossing SSR (Solid State Relay)?", "id": "SSR Yang Aktif Hanya Saat Tegangan AC Nol." },
  { "en": "Apa Itu Random-Switching SSR (Solid State Relay)?", "id": "SSR Aktif Seketika Saat Sinyal Pemicu Diberikan." },
  { "en": "Kapan Random-Switching SSR (Solid State Relay) Digunakan?", "id": "Untuk Kontrol Fasa Dan Beban Induktif." },
  { "en": "Apa Itu Opto-isolator TRIAC Driver?", "id": "Optocoupler Untuk Mengisolasi Dan Memicu TRIAC." },
  { "en": "Apa Itu Charge-Coupled Device (CCD)?", "id": "Perangkat Semikonduktor Untuk Sensor Gambar." },
  { "en": "Apa Itu Sensor Gambar CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Teknologi Sensor Gambar Alternatif Selain CCD." },
  { "en": "Apa Itu Efek Termoelektrik?", "id": "Fenomena Konversi Langsung Antara Panas Dan Listrik." },
  { "en": "Apa Itu Peltier Cooler (TEC)?", "id": "Perangkat Pendingin Berdasarkan Efek Termoelektrik Peltier." },
  { "en": "Apa Itu Angka Kebisingan (Noise Figure)?", "id": "Ukuran Degradasi SNR Oleh Suatu Komponen." },
  { "en": "Apa Itu Dither Dalam Pemrosesan Sinyal?", "id": "Penambahan Derau Disengaja Mencegah Distorsi Kuantisasi." },
  { "en": "Apa Itu Aliasing Temporal?", "id": "Ilusi Gerakan Terbalik Atau Diam." },
  { "en": "Apa Itu Distorsi Intermodulasi (IMD - Intermodulation Distortion)?", "id": "Distorsi Akibat Sinyal Non-linear Banyak Frekuensi." },
  { "en": "Apa Itu Titik Intersep Orde Ketiga (Third-Order Intercept Point)?", "id": "Ukuran Linearitas Komponen Frekuensi Radio." },
  { "en": "Apa Itu Rangkaian Resistor Ladder?", "id": "Rangkaian Resistor Untuk Konverter Digital-ke-Analog (DAC)." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter) R-2R Ladder?", "id": "Jenis DAC Hanya Membutuhkan Dua Nilai Resistor." },
  { "en": "Apa Itu Tegangan Referensi (Reference Voltage)?", "id": "Tegangan Stabil Yang Digunakan Sebagai Acuan." },
  { "en": "Apa Itu Detektor Brown-out (BOD)?", "id": "Rangkaian Pemantau Tegangan Catu Daya Mikrokontroler." },
  { "en": "Apa Itu Real-Time Clock (RTC)?", "id": "Sirkuit Jam Yang Terus Berjalan Tanpa Daya." },
  { "en": "Apa Itu In-System Programming (ISP)?", "id": "Memprogram Perangkat Langsung Di Dalam Rangkaian Akhir." },
  { "en": "Apa Itu Verilog Dan VHDL?", "id": "Bahasa Deskripsi Perangkat Keras." },
  { "en": "Untuk Apa Verilog Dan VHDL Digunakan?", "id": "Mendesain Sirkuit Digital Untuk FPGA Atau ASIC." },
  { "en": "Apa Kepanjangan Dari ASIC (Application-Specific Integrated Circuit)?", "id": "Sirkuit Terpadu Khusus Aplikasi." },
  { "en": "Apa Beda FPGA Dan ASIC?", "id": "FPGA Dapat Diprogram Ulang, ASIC Bersifat Permanen." },
  { "en": "Apa Itu Elektromigrasi?", "id": "Pergerakan Ion Logam Penyebab Kegagalan IC." },
  { "en": "Apa Itu FMEA (Failure Mode and Effects Analysis)?", "id": "Analisis Mode Kegagalan Dan Efeknya." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures)?", "id": "Waktu Rata-Rata Antar Kegagalan Perangkat." },
  { "en": "Apa Itu MTTR (Mean Time To Repair)?", "id": "Waktu Rata-Rata Yang Dibutuhkan Untuk Perbaikan." },
  { "en": "Apa Itu Ketersediaan (Availability)?", "id": "Proporsi Waktu Perangkat Beroperasi Normal." },
  { "en": "Apa Itu Derating Komponen?", "id": "Mengoperasikan Komponen Di Bawah Rating Maksimumnya." },
  { "en": "Mengapa Derating Komponen Penting?", "id": "Meningkatkan Keandalan Dan Umur Perangkat." },
  { "en": "Apa Itu Kapasitansi Parasitik?", "id": "Kapasitansi Tidak Diinginkan Antar Elemen Rangkaian." },
  { "en": "Apa Itu Induktansi Parasitik?", "id": "Induktansi Tidak Diinginkan Pada Jalur Konduktor." },
  { "en": "Apa Itu Transmission Gate (Sakelar Analog)?", "id": "Sakelar Elektronik Berbasis CMOS Untuk Sinyal Analog." },
  { "en": "Apa Itu Bootloader?", "id": "Program Kecil Untuk Memuat Sistem Operasi." },
  { "en": "Apa Itu MOSFET Gerbang Mengambang (Floating Gate)?", "id": "Jenis MOSFET Penyimpan Data Di Memori Non-Volatile." },
  { "en": "Di Mana MOSFET Gerbang Mengambang Digunakan?", "id": "Memori Flash, EEPROM, Dan EPROM." },
  { "en": "Apa Itu FeRAM (Ferroelectric RAM)?", "id": "RAM Non-Volatile Dengan Kecepatan Tulis Tinggi." },
  { "en": "Apa Itu MRAM (Magnetoresistive RAM)?", "id": "RAM Non-Volatile Penyimpan Data Magnetik." },
  { "en": "Apa Itu Phase-Change Memory (PCM)?", "id": "Memori Non-Volatile Berdasarkan Perubahan Fasa Material." },
  { "en": "Apa Itu Balun (Balanced to Unbalanced)?", "id": "Transformator Penghubung Jalur Seimbang, Tidak Seimbang." },
  { "en": "Kapan Sebuah Balun Dibutuhkan?", "id": "Menghubungkan Antena Dipol Ke Kabel Koaksial." },
  { "en": "Apa Itu Circulator?", "id": "Perangkat Tiga Port Pengarah Sinyal Searah." },
  { "en": "Apa Itu Isolator Frekuensi Radio (RF Isolator)?", "id": "Perangkat Dua Port Pelewat Sinyal Satu Arah." },
  { "en": "Apa Itu Duplexer?", "id": "Memungkinkan Antena Tunggal Untuk Transmit Dan Receive." },
  { "en": "Apa Itu Penala Antena Otomatis (AAT)?", "id": "Menyesuaikan Impedansi Antena Secara Otomatis." },
  { "en": "Apa Itu Diagram Smith (Smith Chart)?", "id": "Alat Grafis Untuk Analisis Saluran Transmisi." },
  { "en": "Apa Itu Neper (Np)?", "id": "Satuan Logaritmik Lain Selain Decibel." },
  { "en": "Apa Itu Bandwidth Fraksional?", "id": "Rasio Bandwidth Terhadap Frekuensi Pusat." },
  { "en": "Apa Itu Amplifier Terdistribusi (Distributed Amplifier)?", "id": "Menggabungkan Transistor Untuk Bandwidth Sangat Lebar." },
  { "en": "Apa Itu Amplifier Cascode?", "id": "Konfigurasi Amplifier Peningkat Bandwidth Dan Isolasi." },
  { "en": "Apa Itu Efek Miller?", "id": "Peningkatan Kapasitansi Input Akibat Penguatan Terbalik." },
  { "en": "Apa Itu Netralisasi Dalam Amplifier RF?", "id": "Teknik Mengatasi Efek Miller Mencegah Osilasi." },
  { "en": "Apa Itu Gyrator?", "id": "Rangkaian Aktif Yang Mensimulasikan Sebuah Induktor." },
  { "en": "Apa Itu Konverter Impedansi Negatif (NIC)?", "id": "Rangkaian Penghasil Impedansi Input Negatif." },
  { "en": "Apa Itu Photomultiplier Tube (PMT)?", "id": "Detektor Cahaya Sangat Sensitif Berbasis Emisi Sekunder." },
  { "en": "Apa Itu Avalanche Photodiode (APD)?", "id": "Fotodioda Dengan Penguatan Internal Melalui Efek Longsoran." },
  { "en": "Apa Itu Serat Optik Mode Tunggal (Single-Mode)?", "id": "Serat Optik Dengan Inti Sangat Kecil." },
  { "en": "Apa Itu Serat Optik Mode Multi (Multi-Mode)?", "id": "Serat Optik Dengan Inti Lebih Besar." },
  { "en": "Mana Yang Lebih Baik Untuk Jarak Jauh?", "id": "Serat Optik Mode Tunggal (Single-Mode)." },
  { "en": "Apa Itu Apertur Numerik (Numerical Aperture) Serat Optik?", "id": "Ukuran Kemampuan Serat Menerima Cahaya." },
  { "en": "Apa Itu Amplifier Kelas G?", "id": "Amplifier Dengan Beberapa Level Tegangan Catu Daya." },
  { "en": "Apa Itu Amplifier Kelas H?", "id": "Amplifier Dengan Tegangan Catu Daya Yang Dimodulasi." },
  { "en": "Apa Beda Audio Seimbang (Balanced) Dan Tidak Seimbang?", "id": "Seimbang Menggunakan Tiga Konduktor, Tahan Derau." },
  { "en": "Apa Itu Konektor XLR?", "id": "Konektor Tiga Pin Umum Untuk Audio Profesional." },
  { "en": "Apa Fungsi Preamplifier Phono?", "id": "Menguatkan Sinyal Lemah Dari Pemutar Piringan Hitam." },
  { "en": "Apa Itu Komponen Simetris Dalam Sistem Tiga Fasa?", "id": "Urutan Positif, Negatif, Dan Nol." },
  { "en": "Apa Itu Urutan Fasa Positif (Positive Sequence)?", "id": "Komponen Seimbang Dengan Urutan Fasa Normal (ABC)." },
  { "en": "Apa Itu Urutan Fasa Negatif (Negative Sequence)?", "id": "Komponen Seimbang Dengan Urutan Fasa Terbalik (ACB)." },
  { "en": "Apa Itu Urutan Fasa Nol (Zero Sequence)?", "id": "Tiga Komponen Fasa Yang Sefasa, Sama Besar." },
  { "en": "Apa Itu Skema Bus Tunggal (Single Bus) Gardu Induk?", "id": "Skema Paling Sederhana Dengan Satu Busbar Utama." },
  { "en": "Apa Itu Sinkronisasi Generator?", "id": "Proses Menghubungkan Generator Secara Paralel Ke Jaringan." },
  { "en": "Apa Syarat Sinkronisasi Generator?", "id": "Tegangan, Frekuensi, Urutan Fasa Harus Sama." },
  { "en": "Apa Itu Representasi Ruang Keadaan (State-Space)?", "id": "Model Matematika Sistem Menggunakan Variabel Keadaan." },
  { "en": "Apa Itu Fungsi Transfer (Transfer Function)?", "id": "Rasio Output Terhadap Input Dalam Domain Laplace." },
  { "en": "Apa Itu Kutub (Poles) Dari Fungsi Transfer?", "id": "Akar Dari Penyebut Polinomial Fungsi Transfer." },
  { "en": "Apa Itu Nol (Zeros) Dari Fungsi Transfer?", "id": "Akar Dari Pembilang Polinomial Fungsi Transfer." },
  { "en": "Apa Pengaruh Posisi Kutub (Poles) Terhadap Sistem?", "id": "Menentukan Stabilitas Dan Respon Transien Sistem." },
  { "en": "Apa Itu Kriteria Stabilitas Nyquist?", "id": "Metode Grafis Menganalisis Stabilitas Sistem Umpan Balik." },
  { "en": "Apa Itu Wafer Silikon Dalam Manufaktur Semikonduktor?", "id": "Kepingan Tipis Silikon Dasar Untuk Membuat IC." },
  { "en": "Apa Itu Die Dalam Manufaktur Semikonduktor?", "id": "Potongan Kecil Wafer Yang Berisi Satu Sirkuit." },
  { "en": "Apa Itu Fotolitografi (Photolithography)?", "id": "Proses Transfer Pola Sirkuit Ke Wafer." },
  { "en": "Apa Itu Etsa (Etching)?", "id": "Proses Menghilangkan Material Secara Selektif Dari Wafer." },
  { "en": "Apa Itu Doping Difusi?", "id": "Memasukkan Dopant Ke Wafer Menggunakan Suhu Tinggi." },
  { "en": "Apa Itu Doping Implantasi Ion?", "id": "Menembakkan Ion Dopant Ke Wafer Dengan Energi Tinggi." },
  { "en": "Apa Itu Spektrum Sebar (Spread Spectrum)?", "id": "Teknik Komunikasi Menyebarkan Sinyal Ke Frekuensi Lebar." },
  { "en": "Apa Kepanjangan Dari DSSS (Direct-Sequence Spread Spectrum)?", "id": "Spektrum Sebar Urutan Langsung." },
  { "en": "Apa Kepanjangan Dari FHSS (Frequency-Hopping Spread Spectrum)?", "id": "Spektrum Sebar Lompatan Frekuensi." },
  { "en": "Apa Kepanjangan Dari CDMA (Code Division Multiple Access)?", "id": "Akses Ganda Pembagian Kode." },
  { "en": "Apa Kepanjangan Dari TDMA (Time Division Multiple Access)?", "id": "Akses Ganda Pembagian Waktu." },
  { "en": "Apa Kepanjangan Dari FDMA (Frequency Division Multiple Access)?", "id": "Akses Ganda Pembagian Frekuensi." },
  { "en": "Apa Itu Flashover Pada Isolator?", "id": "Pelepasan Muatan Listrik Di Sepanjang Permukaan Isolator." },
  { "en": "Apa Itu Breakdown Dalam Material Dielektrik?", "id": "Kegagalan Isolasi Menyebabkan Arus Mengalir." },
  { "en": "Apa Itu Polyfuse (Sekring Dapat Direset)?", "id": "Sekring Yang Dapat Reset Sendiri Setelah Dingin." },
  { "en": "Apa Itu Dioda TVS (Transient Voltage Suppressor)?", "id": "Dioda Pelindung Dari Lonjakan Tegangan Sangat Cepat." },
  { "en": "Apa Kepanjangan Dari VNA (Vector Network Analyzer)?", "id": "Penganalisis Jaringan Vektor." },
  { "en": "Apa Fungsi VNA (Vector Network Analyzer)?", "id": "Mengukur Parameter Jaringan RF (Seperti S-parameters)." },
  { "en": "Apa Itu Analisator Distorsi (Distortion Analyzer)?", "id": "Mengukur Tingkat Distorsi Dalam Sinyal Audio." },
  { "en": "Apa Itu Analisator Protokol (Protocol Analyzer)?", "id": "Merekam Dan Menganalisis Lalu Lintas Data Jaringan." },
  { "en": "Apa Itu Bumbung Hampa (Vacuum Tube)?", "id": "Komponen Elektronik Aktif Pengontrol Aliran Elektron." },
  { "en": "Sebutkan Jenis Bumbung Hampa (Vacuum Tube)?", "id": "Dioda, Trioda, Tetroda, Pentoda." },
  { "en": "Apa Itu Trioda?", "id": "Bumbung Hampa Dengan Tiga Elektroda (Katoda, Grid, Anoda)." },
  { "en": "Apa Fungsi Grid Pada Trioda?", "id": "Mengontrol Aliran Elektron Dari Katoda Ke Anoda." },
  { "en": "Apa Itu Efek Edison?", "id": "Emisi Elektron Dari Filamen Panas (Emisi Termionik)." },
  { "en": "Apa Itu Kapasitansi Antar Elektroda?", "id": "Kapasitansi Parasitik Antara Elektroda Dalam Tabung Vakum." },
  { "en": "Apa Itu Osilator Relaksasi (Relaxation Oscillator)?", "id": "Osilator Non-Linear Penghasil Gelombang Non-Sinusoidal." },
  { "en": "Sebutkan Contoh Osilator Relaksasi?", "id": "Multivibrator Astabil." },
  { "en": "Apa Itu Gallium Nitride (GaN)?", "id": "Semikonduktor Untuk Elektronika Daya Frekuensi Tinggi." },
  { "en": "Apa Itu Silicon Carbide (SiC)?", "id": "Semikonduktor Untuk Aplikasi Tegangan, Suhu Tinggi." },
  { "en": "Apa Keuntungan Transistor GaN (Gallium Nitride) Dan SiC (Silicon Carbide)?", "id": "Efisiensi Lebih Tinggi, Ukuran Lebih Kecil." },
  { "en": "Apa Itu Tegangan Treshold (Threshold Voltage) MOSFET?", "id": "Tegangan Gerbang Minimum Menghidupkan Transistor." },
  { "en": "Apa Itu Kurva Karakteristik I-V?", "id": "Grafik Hubungan Antara Arus (I) Dan Tegangan (V)." },
  { "en": "Apa Itu Daerah Linear (Ohmik) MOSFET?", "id": "Daerah Operasi MOSFET Bertindak Seperti Resistor." },
  { "en": "Apa Itu Daerah Saturasi MOSFET?", "id": "Daerah Operasi Di Mana Arus Drain Konstan." },
  { "en": "Apa Itu Transkonduktansi (Transconductance)?", "id": "Efektivitas Tegangan Gerbang Mengontrol Arus Drain." },
  { "en": "Apa Itu Modulasi Panjang Kanal?", "id": "Efek Pengurangan Panjang Kanal Efektif Di MOSFET." },
  { "en": "Apa Itu Hot Carrier Injection?", "id": "Mekanisme Degradasi Yang Mempengaruhi Keandalan MOSFET." },
  { "en": "Apa Itu Imunitas Latchup?", "id": "Kemampuan Sirkuit CMOS Menahan Terjadinya Latchup." },
  { "en": "Apa Itu Single Event Upset (SEU)?", "id": "Perubahan Keadaan Bit Akibat Radiasi Partikel Tunggal." },
  { "en": "Di Mana Single Event Upset (SEU) Menjadi Masalah?", "id": "Elektronik Di Luar Angkasa, Ketinggian Tinggi." },
  { "en": "Apa Itu Radiasi Pengion (Ionizing Radiation)?", "id": "Radiasi Dengan Energi Cukup Melepaskan Elektron." },
  { "en": "Apa Itu Pengerasan Radiasi (Radiation Hardening)?", "id": "Desain Komponen Elektronik Agar Tahan Radiasi." },
  { "en": "Apa Itu Derau Fasa (Phase Noise)?", "id": "Fluktuasi Fasa Sesaat Pada Sinyal Osilator." },
  { "en": "Apa Efek Dari Derau Fasa (Phase Noise)?", "id": "Mengurangi Kualitas Sistem Komunikasi Dan Radar." },
  { "en": "Apa Itu Variansi Allan (Allan Variance)?", "id": "Ukuran Stabilitas Frekuensi Osilator Domain Waktu." },
  { "en": "Apa Itu OCXO (Oven-Controlled Crystal Oscillator)?", "id": "Osilator Kristal Dalam Oven Untuk Stabilitas Suhu." },
  { "en": "Apa Itu TCXO (Temperature-Compensated Crystal Oscillator)?", "id": "Osilator Kristal Dengan Sirkuit Kompensasi Suhu." },
  { "en": "Mana Yang Paling Stabil, OCXO, TCXO, Atau Kristal Biasa?", "id": "OCXO (Oven-Controlled Crystal Oscillator)." },
  { "en": "Apa Itu Direct Digital Synthesis (DDS)?", "id": "Teknik Menghasilkan Gelombang Analog Secara Digital." },
  { "en": "Apa Itu Urutan-M (M-sequence)?", "id": "Urutan Biner Semu-Acak Dengan Panjang Maksimum." },
  { "en": "Apa Itu Kode Barker?", "id": "Urutan Biner Dengan Sifat Autokorelasi Baik." },
  { "en": "Di Mana Kode Barker Digunakan?", "id": "Sinkronisasi, Radar, Dan Spektrum Sebar." },
  { "en": "Apa Itu Matched Filter?", "id": "Filter Optimal Untuk Mendeteksi Sinyal Dikenal." },
  { "en": "Apa Itu Quadrature Mirror Filter (QMF)?", "id": "Filter Yang Digunakan Dalam Pengkodean Sub-band." },
  { "en": "Apa Itu Transformasi Wavelet?", "id": "Representasi Sinyal Dalam Skala Waktu, Frekuensi." },
  { "en": "Apa Itu Baterai Sel Koin (Coin Cell)?", "id": "Baterai Kecil Berbentuk Koin." },
  { "en": "Apa Itu Self-Discharge Pada Baterai?", "id": "Hilangnya Muatan Baterai Alami Saat Tidak Digunakan." },
  { "en": "Apa Itu Kapasitas Baterai?", "id": "Jumlah Muatan Yang Dapat Disimpan Baterai." },
  { "en": "Apa Satuan Kapasitas Baterai?", "id": "Ampere-jam (Ah) Atau Milliampere-jam (mAh)." },
  { "en": "Apa Itu C-rate Pada Baterai?", "id": "Ukuran Laju Pengisian Atau Pengosongan Baterai." },
  { "en": "Apa Artinya Pengisian 1C?", "id": "Mengisi Baterai Hingga Penuh Dalam Satu Jam." },
  { "en": "Apa Itu Superkapasitor (Ultracapacitor)?", "id": "Kapasitor Dengan Kepadatan Energi Sangat Tinggi." },
  { "en": "Apa Beda Baterai Dan Superkapasitor?", "id": "Superkapasitor Mengisi Cepat, Umur Siklus Panjang." },
  { "en": "Apa Itu Pemanenan Energi (Energy Harvesting)?", "id": "Mengumpulkan Energi Dari Sumber Lingkungan." },
  { "en": "Apa Itu Tegangan Nominal Baterai?", "id": "Tegangan Rata-Rata Baterai Saat Beroperasi." },
  { "en": "Apa Itu Topologi Konverter SEPIC?", "id": "Konverter DC-DC Yang Dapat Menaikkan/Menurunkan Tegangan." },
  { "en": "Apa Itu Ground Bounce?", "id": "Lonjakan Tegangan Pada Jalur Ground Akibat Switching." },
  { "en": "Apa Itu Power Supply Rejection Ratio (PSRR)?", "id": "Kemampuan Sirkuit Menolak Derau Catu Daya." },
  { "en": "Apa Itu Agresor Dan Korban Crosstalk?", "id": "Agresor Penyebab, Korban Jalur Terdampak." },
  { "en": "Apa Itu Near-End Crosstalk (NEXT)?", "id": "Crosstalk Diukur Di Ujung Sama Dengan Sumber." },
  { "en": "Apa Itu Far-End Crosstalk (FEXT)?", "id": "Crosstalk Diukur Di Ujung Berlawanan Sumber." },
  { "en": "Apa Itu Kerugian Sisipan (Insertion Loss)?", "id": "Kehilangan Kekuatan Sinyal Akibat Penyisipan Komponen." },
  { "en": "Apa Itu Kerugian Balik (Return Loss)?", "id": "Ukuran Sinyal Yang Dipantulkan Kembali Ke Sumber." },
  { "en": "Apa Itu Shielded Twisted Pair (STP)?", "id": "Kabel Pasangan Berpilin Dengan Lapisan Pelindung." },
  { "en": "Apa Itu Unshielded Twisted Pair (UTP)?", "id": "Kabel Pasangan Berpilin Tanpa Lapisan Pelindung." },
  { "en": "Apa Kepanjangan Dari FFT (Fast Fourier Transform)?", "id": "Transformasi Fourier Cepat." },
  { "en": "Apa Keuntungan FFT (Fast Fourier Transform) Dibanding DFT?", "id": "Jauh Lebih Cepat Secara Komputasi." },
  { "en": "Apa Itu Fungsi Windowing Dalam Analisis Sinyal?", "id": "Mengurangi Kebocoran Spektral (Spectral Leakage)." },
  { "en": "Sebutkan Contoh Fungsi Windowing?", "id": "Hamming, Hanning, Blackman, Dan Kaiser." },
  { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Digital Dengan Respon Impuls Terbatas." },
  { "en": "Apa Karakteristik Utama Filter FIR (Finite Impulse Response)?", "id": "Selalu Stabil, Memiliki Fasa Linear." },
  { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Digital Dengan Respon Impuls Tak Terbatas." },
  { "en": "Apa Karakteristik Utama Filter IIR (Infinite Impulse Response)?", "id": "Lebih Efisien, Tapi Bisa Tidak Stabil." },
  { "en": "Apa Beda Termistor NTC (Negative Temperature Coefficient) Dan PTC?", "id": "Hambatan NTC Turun, PTC Naik Saat Suhu Naik." },
  { "en": "Apa Itu Mode Fotovoltaik Pada Fotodioda?", "id": "Fotodioda Menghasilkan Tegangan Tanpa Bias Eksternal." },
  { "en": "Apa Itu Mode Fotokonduktif Pada Fotodioda?", "id": "Fotodioda Mengubah Arus Bocor Dengan Bias Mundur." },
  { "en": "Mana Mode Fotodioda Yang Lebih Cepat?", "id": "Mode Fotokonduktif." },
  { "en": "Apa Itu Matriks Admitansi Bus (Ybus)?", "id": "Representasi Admitansi Jaringan Dalam Sistem Tenaga." },
  { "en": "Apa Itu Matriks Impedansi Bus (Zbus)?", "id": "Representasi Impedansi Jaringan Dalam Sistem Tenaga." },
  { "en": "Apa Itu Economic Dispatch Dalam Sistem Tenaga?", "id": "Menjadwalkan Pembangkit Listrik Dengan Biaya Terendah." },
  { "en": "Apa Itu Automatic Generation Control (AGC)?", "id": "Mengatur Output Generator Menjaga Frekuensi Jaringan." },
  { "en": "Sebutkan Empat Persamaan Maxwell?", "id": "Hukum Gauss (Listrik, Magnet), Faraday, Ampere-Maxwell." },
  { "en": "Apa Itu Vektor Poynting?", "id": "Arah Dan Besaran Transfer Energi Elektromagnetik." },
  { "en": "Apa Itu Impedansi Gelombang Ruang Hampa?", "id": "Rasio Medan Listrik Terhadap Medan Magnet." },
  { "en": "Berapa Nilai Impedansi Gelombang Ruang Hampa?", "id": "Sekitar 377 Ohm." },
  { "en": "Apa Itu Margin Penguatan (Gain Margin) Dari Bode Plot?", "id": "Ukuran Seberapa Jauh Penguatan Dari Ketidakstabilan." },
  { "en": "Apa Itu Margin Fasa (Phase Margin) Dari Bode Plot?", "id": "Ukuran Seberapa Jauh Fasa Dari Ketidakstabilan." },
  { "en": "Apa Itu Kompensator Lead-Lag (Lead-Lag Compensator)?", "id": "Komponen Sistem Kontrol Peningkat Respon, Stabilitas." },
  { "en": "Apa Kepanjangan PPM (Pulse Position Modulation)?", "id": "Modulasi Posisi Pulsa." },
  { "en": "Di Mana PPM (Pulse Position Modulation) Umum Digunakan?", "id": "Sistem Remote Control (RC) Untuk Servo." },
  { "en": "Apa Itu Resolver?", "id": "Sensor Elektromekanis Pengukur Posisi Sudut (Analog)." },
  { "en": "Apa Beda Encoder Dan Resolver?", "id": "Encoder Digital, Resolver Mengeluarkan Sinyal Analog." },
  { "en": "Apa Itu Optical Interrupter (Photointerrupter)?", "id": "Sensor Pendeteksi Objek Pemutus Jalur Cahaya." },
  { "en": "Apa Kepanjangan Dari VU (Volume Unit) Meter?", "id": "Meteran Unit Volume." },
  { "en": "Apa Yang Diukur Oleh VU (Volume Unit) Meter?", "id": "Level Rata-Rata Sinyal Audio." },
  { "en": "Apa Itu Phantom Power?", "id": "Daya DC (Direct Current) Dikirim Melalui Kabel Mikrofon." },
  { "en": "Untuk Apa Phantom Power Digunakan?", "id": "Memberi Daya Pada Mikrofon Kondensor Aktif." },
  { "en": "Apa Itu Jaringan Crossover Speaker?", "id": "Filter Pemisah Sinyal Audio Ke Driver Speaker." },
  { "en": "Apa Itu Koneksi Kelvin (Pengukuran Empat Kawat)?", "id": "Metode Pengukuran Hambatan Rendah Secara Akurat." },
  { "en": "Mengapa Koneksi Kelvin (Pengukuran Empat Kawat) Akurat?", "id": "Mengeliminasi Efek Hambatan Kabel Pengukuran." },
  { "en": "Apa Itu Uji Hipot (High Potential)?", "id": "Pengujian Kekuatan Isolasi Listrik Tegangan Tinggi." },
  { "en": "Apa Itu Uji Resistansi Isolasi?", "id": "Mengukur Hambatan Total Suatu Sistem Isolasi." },
  { "en": "Apa Nama Alat Uji Resistansi Isolasi?", "id": "Megohmmeter Atau Insulation Resistance Tester." },
  { "en": "Apa Itu Mu-metal?", "id": "Paduan Nikel-Besi Dengan Permeabilitas Magnetik Tinggi." },
  { "en": "Apa Fungsi Utama Dari Mu-metal?", "id": "Sebagai Pelindung Terhadap Medan Magnet Statis." },
  { "en": "Apa Kepanjangan Dari PZT (Lead Zirconate Titanate)?", "id": "Timbal Zirkonat Titanat." },
  { "en": "Apa Sifat Utama Material PZT (Lead Zirconate Titanate)?", "id": "Sifat Piezoelektrik Yang Sangat Kuat." },
  { "en": "Apa Itu Sistem Waktu Nyata (Real-Time System)?", "id": "Sistem Komputasi Dengan Batasan Waktu Ketat." },
  { "en": "Apa Beda Sistem Waktu Nyata Keras Dan Lunak?", "id": "Keras Gagal Total, Lunak Mengalami Degradasi Kinerja." },
  { "en": "Apa Itu Jitter Clock?", "id": "Variasi Periode Sinyal Clock Dari Nilai Idealnya." },
  { "en": "Apa Itu Skew Clock?", "id": "Perbedaan Waktu Tiba Sinyal Clock Di Titik Berbeda." },
  { "en": "Apa Itu Jaringan Distribusi Clock (Clock Tree)?", "id": "Jaringan Pendistribusi Sinyal Clock Secara Merata." },
  { "en": "Apa Itu Gated Clock?", "id": "Teknik Menghentikan Clock Ke Blok Tidak Aktif." },
  { "en": "Apa Tujuan Gated Clock?", "id": "Mengurangi Konsumsi Daya Total Pada Chip." },
  { "en": "Apa Itu Detektor Kuadratur?", "id": "Demodulator Untuk Sinyal Yang Dimodulasi Secara Kuadratur." },
  { "en": "Apa Itu Demodulasi Koheren?", "id": "Demodulasi Yang Membutuhkan Sinyal Referensi Fasa Terkunci." },
  { "en": "Apa Itu Demodulasi Non-koheren?", "id": "Demodulasi Yang Tidak Membutuhkan Referensi Fasa." },
  { "en": "Apa Itu Detektor Selubung (Envelope Detector)?", "id": "Rangkaian Elektronik Untuk Mendemodulasi Sinyal AM." },
  { "en": "Apa Itu Decimation Dalam DSP (Digital Signal Processing)?", "id": "Proses Mengurangi Laju Pencuplikan Sinyal Digital." },
  { "en": "Apa Itu Interpolasi Dalam DSP (Digital Signal Processing)?", "id": "Proses Meningkatkan Laju Pencuplikan Sinyal Digital." },
  { "en": "Apa Itu Fenomena Gibbs?", "id": "Munculnya Riak Dekat Diskontinuitas Dalam Representasi Fourier." },
  { "en": "Apa Itu Fast Walsh-Hadamard Transform (FWHT)?", "id": "Transformasi Matematis Mirip FFT Tanpa Perkalian." },
  { "en": "Apa Itu Discrete Cosine Transform (DCT)?", "id": "Transformasi Yang Umum Digunakan Dalam Kompresi Gambar." },
  { "en": "Di Mana DCT (Discrete Cosine Transform) Paling Dikenal?", "id": "Algoritma Kompresi Gambar JPEG." },
  { "en": "Apa Itu Kode Gray (Gray Code)?", "id": "Urutan Biner Dua Nilai Berurutan Beda 1 Bit." },
  { "en": "Apa Keuntungan Kode Gray (Gray Code)?", "id": "Mengurangi Error Pada Rotary Encoder Mekanis." },
  { "en": "Apa Itu Pengkodean One-Hot (One-Hot Encoding)?", "id": "Representasi Status Menggunakan Satu Bit Tinggi." },
  { "en": "Apa Itu Finite State Machine (FSM)?", "id": "Model Komputasi Dengan Jumlah Keadaan Terbatas." },
  { "en": "Sebutkan Dua Jenis FSM (Finite State Machine)?", "id": "Mesin Moore Dan Mesin Mealy." },
  { "en": "Apa Beda Mesin Moore Dan Mealy?", "id": "Output Moore Tergantung Keadaan, Mealy Keadaan, Input." },
  { "en": "Apa Itu Pipeline Dalam Arsitektur Prosesor?", "id": "Teknik Memecah Eksekusi Instruksi Menjadi Beberapa Tahap." },
  { "en": "Apa Tujuan Pipeline?", "id": "Meningkatkan Throughput Instruksi (Instruksi Per Waktu)." },
  { "en": "Apa Itu Pipeline Hazard?", "id": "Kondisi Yang Menghalangi Instruksi Berikutnya Dijalankan." },
  { "en": "Apa Itu Catu Daya Terregulasi Linear?", "id": "Regulator Yang Menggunakan Transistor Di Daerah Linear." },
  { "en": "Apa Kerugian Regulator Linear?", "id": "Efisiensi Rendah Dan Menghasilkan Banyak Panas." },
  { "en": "Apa Itu Dropout Voltage Pada Regulator?", "id": "Beda Tegangan Input-Output Minimum Agar Tetap Teregulasi." },
  { "en": "Apa Itu Arus Diam (Quiescent Current)?", "id": "Arus Konsumsi Regulator Saat Tanpa Beban." },
  { "en": "Apa Itu Regulasi Jalur (Line Regulation)?", "id": "Kemampuan Menjaga Output Stabil Saat Input Berubah." },
  { "en": "Apa Itu Regulasi Beban (Load Regulation)?", "id": "Kemampuan Menjaga Output Stabil Saat Beban Berubah." },
  { "en": "Apa Itu Ripple Rejection Ratio?", "id": "Kemampuan Regulator Menolak Riak Dari Tegangan Input." },
  { "en": "Apa Itu Kapasitor Tantalum?", "id": "Jenis Kapasitor Elektrolit Dengan Kinerja Tinggi." },
  { "en": "Apa Itu Kapasitor Film (Film Capacitor)?", "id": "Kapasitor Dengan Dielektrik Film Plastik Non-Polar." },
  { "en": "Apa Itu Kapasitor Mika Perak (Silver Mica)?", "id": "Kapasitor Sangat Stabil Untuk Aplikasi Frekuensi Radio." },
  { "en": "Apa Itu Kode Kapasitor Keramik?", "id": "Tiga Angka Penanda Nilai Kapasitansi (Pikofarad)." },
  { "en": "Bagaimana Cara Membaca Kode Kapasitor 104?", "id": "10 Diikuti 4 Nol, 100.000 pF Atau 100 nF." },
  { "en": "Apa Itu Kompensasi Sambungan Dingin Termokopel?", "id": "Koreksi Untuk Suhu Di Titik Sambungan Termokopel." },
  { "en": "Apa Itu Pirometer Radiasi (Radiation Pyrometer)?", "id": "Sensor Suhu Tanpa Kontak Berdasarkan Radiasi Termal." },
  { "en": "Apa Itu Bolometer?", "id": "Detektor Radiasi Elektromagnetik Dengan Mengukur Pemanasan." },
  { "en": "Apa Itu Sakelar Efek Hall?", "id": "Sakelar Solid-State Yang Diaktifkan Oleh Medan Magnet." },
  { "en": "Apa Itu Sensor Proksimitas Kapasitif?", "id": "Sensor Pendeteksi Objek Dengan Perubahan Kapasitansi." },
  { "en": "Apa Itu Sensor Proksimitas Induktif?", "id": "Sensor Pendeteksi Objek Logam Dengan Perubahan Induktansi." },
  { "en": "Apa Itu Sensor Ultrasonik?", "id": "Sensor Pengukur Jarak Menggunakan Gelombang Suara Ultrasonik." },
  { "en": "Apa Itu Sensor Time-of-Flight (ToF)?", "id": "Sensor Pengukur Jarak Berdasarkan Waktu Tempuh Cahaya." },
  { "en": "Apa Itu Resistor Shunt?", "id": "Resistor Presisi Hambatan Rendah Pengukur Arus." },
  { "en": "Bagaimana Mengukur Arus Dengan Resistor Shunt?", "id": "Mengukur Penurunan Tegangan Kecil Pada Resistor." },
  { "en": "Apa Itu Konverter Tegangan-ke-Frekuensi (VFC)?", "id": "Rangkaian Penghasil Frekuensi Proporsional Tegangan Input." },
  { "en": "Apa Itu Konverter Frekuensi-ke-Tegangan (FVC)?", "id": "Rangkaian Penghasil Tegangan Proporsional Frekuensi Input." },
  { "en": "Apa Itu Filter SAW (Surface Acoustic Wave)?", "id": "Filter Frekuensi Radio Berbasis Gelombang Akustik Permukaan." },
  { "en": "Apa Itu Filter BAW (Bulk Acoustic Wave)?", "id": "Filter Frekuensi Radio Alternatif Dengan Kinerja Tinggi." },
  { "en": "Apa Itu Osilator Resonator Dielektrik (DRO)?", "id": "Osilator Gelombang Mikro Stabil Menggunakan Resonator Dielektrik." },
  { "en": "Apa Itu Interkoneksi Optik?", "id": "Menggunakan Cahaya Untuk Transmisi Data Antar Chip." },
  { "en": "Apa Itu Spintronik?", "id": "Bidang Elektronik Yang Memanfaatkan Spin Elektron." },
  { "en": "Apa Itu Quantum Tunneling?", "id": "Fenomena Partikel Menembus Penghalang Energi Potensial." },
  { "en": "Apa Itu Sambungan Josephson (Josephson Junction)?", "id": "Sambungan Dua Superkonduktor Dipisahkan Lapisan Tipis." },
  { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Magnetometer Sangat Sensitif Berbasis Sambungan Josephson." },
  { "en": "Apa Itu Space Vector Modulation (SVM)?", "id": "Teknik PWM Canggih Kendali Inverter Tiga Fasa." },
  { "en": "Apa Itu Droop Control?", "id": "Metode Berbagi Beban Antara Sumber Daya Paralel." },
  { "en": "Apa Itu Konverter Resonan LLC?", "id": "Jenis Konverter Resonan DC-DC Efisiensi Tinggi." },
  { "en": "Apa Itu Topologi Konverter Flyback?", "id": "Konverter DC-DC Terisolasi Berdasarkan Induktor Gandeng." },
  { "en": "Apa Itu Static Timing Analysis (STA)?", "id": "Analisis Waktu Penjalaran Sinyal Dalam Sirkuit Digital." },
  { "en": "Apa Itu Setup Time Dalam Rangkaian Flip-Flop?", "id": "Waktu Minimum Data Stabil Sebelum Tepi Clock." },
  { "en": "Apa Itu Hold Time Dalam Rangkaian Flip-Flop?", "id": "Waktu Minimum Data Stabil Setelah Tepi Clock." },
  { "en": "Apa Akibat Pelanggaran Setup Time?", "id": "Metastabilitas Atau Kegagalan Pengambilan Data." },
  { "en": "Apa Akibat Pelanggaran Hold Time?", "id": "Metastabilitas Atau Kegagalan Pengambilan Data." },
  { "en": "Apa Itu Carrier-to-Noise Ratio (CNR)?", "id": "Rasio Daya Sinyal Pembawa Terhadap Daya Derau." },
  { "en": "Apa Itu Error Vector Magnitude (EVM)?", "id": "Ukuran Akurasi Sinyal Modulasi Digital." },
  { "en": "Apa Itu Pengkodean Kanal (Channel Coding)?", "id": "Menambahkan Redundansi Untuk Melawan Error Transmisi." },
  { "en": "Apa Itu Polarisasi Eliptikal?", "id": "Polarisasi Gelombang Elektromagnetik Berbentuk Elips." },
  { "en": "Apa Itu Mode TE (Transverse Electric) Dalam Waveguide?", "id": "Medan Listrik Tegak Lurus Arah Propagasi." },
  { "en": "Apa Itu Mode TM (Transverse Magnetic) Dalam Waveguide?", "id": "Medan Magnet Tegak Lurus Arah Propagasi." },
  { "en": "Apa Itu Antena Tambalan (Patch Antenna)?", "id": "Antena Berprofil Rendah Yang Dicetak Pada PCB." },
  { "en": "Apa Itu Antena Corong (Horn Antenna)?", "id": "Antena Berbentuk Corong Pengarah Gelombang Radio." },
  { "en": "Apa Itu Lock-In Amplifier?", "id": "Amplifier Pengekstrak Sinyal Dari Lingkungan Sangat Bising." },
  { "en": "Apa Itu Arbitrary Waveform Generator (AWG)?", "id": "Generator Sinyal Penghasil Bentuk Gelombang Kustom." },
  { "en": "Apa Itu Metode Tuning PID Ziegler-Nichols?", "id": "Metode Heuristik Untuk Menentukan Parameter PID." },
  { "en": "Apa Itu Kontrol Kaskade (Cascade Control)?", "id": "Struktur Kontrol Dengan Loop Dalam Dan Luar." },
  { "en": "Apa Itu Kontrol Umpan Maju (Feedforward Control)?", "id": "Mengantisipasi Gangguan Sebelum Mempengaruhi Output." },
  { "en": "Apa Itu Konvensi Titik (Dot Convention) Pada Trafo?", "id": "Menandai Polaritas Relatif Lilitan Transformator." },
  { "en": "Apa Itu Induktansi Timbal Balik (Mutual Inductance)?", "id": "Induksi Tegangan Akibat Arus Di Kumparan Lain." },
  { "en": "Apa Satuan Induktansi Timbal Balik?", "id": "Henry (H)." },
  { "en": "Apa Itu Koefisien Gandengan (Coupling Coefficient)?", "id": "Ukuran Seberapa Erat Dua Induktor Terhubung Magnetis." },
  { "en": "Berapa Nilai Koefisien Gandengan Ideal?", "id": "Satu (1)." },
  { "en": "Apa Itu Jarak Rambat (Creepage) Pada PCB?", "id": "Jarak Terpendek Antara Konduktor Di Permukaan." },
  { "en": "Apa Itu Jarak Bebas (Clearance) Pada PCB?", "id": "Jarak Terpendek Antara Konduktor Melalui Udara." },
  { "en": "Mengapa Creepage Dan Clearance Penting?", "id": "Mencegah Flashover Dan Hubung Singkat." },
  { "en": "Apa Kepanjangan SIL (Safety Integrity Level)?", "id": "Tingkat Integritas Keselamatan." },
  { "en": "Apa Yang Diukur Oleh SIL (Safety Integrity Level)?", "id": "Keandalan Fungsi Keselamatan Terkait Risiko." },
  { "en": "Apa Itu Deret Fourier (Fourier Series)?", "id": "Representasi Sinyal Periodik Sebagai Jumlah Sinusoida." },
  { "en": "Apa Itu Koefisien Fourier?", "id": "Amplitudo Dari Setiap Komponen Sinusoida." },
  { "en": "Apa Itu Spektrum Sinyal?", "id": "Representasi Sinyal Dalam Domain Frekuensi." },
  { "en": "Apa Itu Kepadatan Spektral Daya (Power Spectral Density)?", "id": "Distribusi Daya Sinyal Terhadap Frekuensi." },
  { "en": "Apa Itu Derau Putih (White Noise)?", "id": "Derau Dengan Kepadatan Spektral Daya Datar." },
  { "en": "Apa Itu Derau Merah Jambu (Pink Noise)?", "id": "Derau Dengan Kepadatan Spektral Daya Menurun." },
  { "en": "Apa Itu Konvolusi (Convolution)?", "id": "Operasi Matematis Penentu Output Sistem LTI." },
  { "en": "Apa Kepanjangan LTI (Linear Time-Invariant) System?", "id": "Sistem Linear Tidak Berubah Waktu." },
  { "en": "Apa Itu Respon Impuls (Impulse Response)?", "id": "Output Sistem LTI Saat Diberi Input Impuls." },
  { "en": "Apa Itu Autokorelasi (Autocorrelation)?", "id": "Korelasi Sinyal Dengan Versi Terdiametrasinya Sendiri." },
  { "en": "Apa Itu Korelasi Silang (Cross-correlation)?", "id": "Ukuran Kemiripan Antara Dua Sinyal Berbeda." },
  { "en": "Apa Itu Cermin Arus (Current Mirror)?", "id": "Rangkaian Penyalin Arus Dari Satu Jalur Aktif." },
  { "en": "Apa Itu Rangkaian Cascode?", "id": "Konfigurasi Amplifier Peningkat Bandwidth, Impedansi Output." },
  { "en": "Apa Itu Sel Gilbert (Gilbert Cell)?", "id": "Sirkuit Mixer Empat Kuadran." },
  { "en": "Apa Itu Pelipat Ganda Tegangan (Voltage Doubler)?", "id": "Rangkaian Penyearah Penghasil Tegangan Dua Kali Lipat." },
  { "en": "Sebutkan Jenis Pelipat Ganda Tegangan?", "id": "Greinacher, Dan Cockcroft-Walton." },
  { "en": "Apa Itu Pelipat Ganda Tegangan Empat Kali (Voltage Quadrupler)?", "id": "Rangkaian Pelipat Ganda Tegangan Input Empat Kali." },
  { "en": "Apa Itu Baterai Sel Basah?", "id": "Baterai Dengan Elektrolit Cair (Contoh: Aki Mobil)." },
  { "en": "Apa Itu Baterai Sel Kering?", "id": "Baterai Dengan Elektrolit Pasta (Contoh: Baterai Alkaline)." },
  { "en": "Apa Itu Efek Memori Pada Baterai?", "id": "Penurunan Kapasitas Baterai NiCd Akibat Pengisian Parsial." },
  { "en": "Apa Itu State of Charge (SoC) Baterai?", "id": "Tingkat Keterisian Baterai Relatif Terhadap Kapasitasnya." },
  { "en": "Apa Itu State of Health (SoH) Baterai?", "id": "Ukuran Kondisi Baterai Dibandingkan Baterai Baru." },
  { "en": "Apa Itu Penyeimbangan Sel (Cell Balancing) Dalam Baterai?", "id": "Menyamakan Tingkat Pengisian Setiap Sel Baterai." },
  { "en": "Apa Itu Thermal Runaway Pada Baterai?", "id": "Kondisi Overheating Yang Merusak Dan Berbahaya." },
  { "en": "Apa Itu Impedansi Internal Baterai?", "id": "Hambatan Efektif Di Dalam Sebuah Baterai." },
  { "en": "Apa Pengaruh Impedansi Internal Baterai?", "id": "Menyebabkan Penurunan Tegangan Saat Dibebani." },
  { "en": "Apa Itu H-Parameter (Hybrid Parameters)?", "id": "Parameter Model Rangkaian Dua Port Transistor." },
  { "en": "Apa Itu Y-Parameter (Admittance Parameters)?", "id": "Parameter Lain Model Rangkaian Dua Port." },
  { "en": "Apa Itu Z-Parameter (Impedance Parameters)?", "id": "Parameter Lain Model Rangkaian Dua Port." },
  { "en": "Apa Itu T-parameters (Scattering Transfer Parameters)?", "id": "Parameter Untuk Menganalisis Jaringan Bertingkat." },
  { "en": "Apa Itu Resonansi Paralel?", "id": "Kondisi Resonansi Dalam Rangkaian LC Paralel." },
  { "en": "Apa Itu Resonansi Seri?", "id": "Kondisi Resonansi Dalam Rangkaian LC Seri." },
  { "en": "Apa Impedansi Rangkaian Resonansi Seri Ideal?", "id": "Nol." },
  { "en": "Apa Impedansi Rangkaian Resonansi Paralel Ideal?", "id": "Tak Terhingga." },
  { "en": "Apa Itu Topologi Filter Sallen-Key?", "id": "Topologi Filter Aktif Yang Populer." },
  { "en": "Apa Itu Topologi Filter Multiple Feedback (MFB)?", "id": "Topologi Filter Aktif Lainnya." },
  { "en": "Apa Itu State Variable Filter?", "id": "Filter Penghasil Output Low-pass, High-pass, Band-pass." },
  { "en": "Apa Itu Filter Biquad?", "id": "Filter Fungsi Transfernya Rasio Dua Polinomial Kuadratik." },
  { "en": "Apa Itu Detektor Fasa (Phase Detector)?", "id": "Sirkuit Penghasil Sinyal Representasi Perbedaan Fasa." },
  { "en": "Apa Itu Charge Pump Phase-Locked Loop (PLL)?", "id": "Jenis PLL Umum Dalam IC Modern." },
  { "en": "Apa Itu Fungsi Transfer Jitter?", "id": "Menjelaskan Bagaimana Jitter Ditransfer Melalui Sistem." },
  { "en": "Apa Itu De-emphasis Dan Pre-emphasis?", "id": "Teknik Peningkatan SNR Dalam Transmisi FM." },
  { "en": "Apa Itu Sirkuit Squelch?", "id": "Sirkuit Pembungkam Audio Saat Sinyal Lemah." },
  { "en": "Apa Itu Companding?", "id": "Proses Kompresi Dan Ekspansi Amplitudo Sinyal." },
  { "en": "Apa Itu A-law Dan μ-law?", "id": "Algoritma Companding Standar Dalam Telekomunikasi Digital." },
  { "en": "Apa Itu Sistem T1/E1?", "id": "Standar Pembawa Telekomunikasi Digital Awal." },
  { "en": "Apa Kepanjangan DTE (Data Terminal Equipment)?", "id": "Peralatan Terminal Data (Contoh: Komputer)." },
  { "en": "Apa Kepanjangan DCE (Data Circuit-terminating Equipment)?", "id": "Peralatan Pemutus Sirkuit Data (Contoh: Modem)." },
  { "en": "Apa Itu Standar Antarmuka RS-232?", "id": "Standar Komunikasi Serial Populer." },
  { "en": "Apa Itu Standar Antarmuka RS-485?", "id": "Standar Komunikasi Serial Diferensial Jarak Jauh." },
  { "en": "Apa Itu Standar Antarmuka RS-422?", "id": "Mirip RS-485 Tapi Untuk Koneksi Satu Arah." },
  { "en": "Apa Itu Isolator Digital?", "id": "Komponen Pengisolasi Sinyal Digital Tanpa Optik." },
  { "en": "Apa Itu Gangguan Tanah (Ground Fault)?", "id": "Hubungan Tidak Disengaja Antara Konduktor, Ground." },
  { "en": "Apa Itu Gangguan Busur Api (Arc Fault)?", "id": "Pelepasan Listrik Berbahaya Akibat Koneksi Buruk." },
  { "en": "Apa Kepanjangan AFCI (Arc Fault Circuit Interrupter)?", "id": "Pemutus Sirkuit Gangguan Busur Api." },
  { "en": "Apa Beda GFCI Dan AFCI?", "id": "GFCI Melindungi Dari Sengatan, AFCI Dari Kebakaran." },
  { "en": "Apa Itu Filter Harmonik?", "id": "Filter Untuk Mengurangi Distorsi Harmonik." },
  { "en": "Apa Itu Filter Harmonik Aktif?", "id": "Filter Aktif Penginjeksi Arus Kompensasi Harmonik." },
  { "en": "Apa Itu Reaktor Detuned?", "id": "Induktor Pencegah Resonansi Pada Bank Kapasitor." },
  { "en": "Apa Itu Point of Common Coupling (PCC)?", "id": "Titik Di Mana Beban Terhubung Ke Jaringan." },
  { "en": "Apa Itu Sag Tegangan (Voltage Sag/Dip)?", "id": "Penurunan Tegangan Jangka Pendek (Beberapa Siklus)." },
  { "en": "Apa Itu Swell Tegangan (Voltage Swell)?", "id": "Kenaikan Tegangan Jangka Pendek (Beberapa Siklus)." },
  { "en": "Apa Itu Kualitas Daya (Power Quality)?", "id": "Ukuran Seberapa Baik Sistem Mendukung Operasi Andal." },
  { "en": "Apa Itu Flicker Tegangan?", "id": "Variasi Tegangan Periodik Penyebab Lampu Berkedip." },
  { "en": "Apa Itu Sistem SCADA (Supervisory Control and Data Acquisition)?", "id": "Sistem Pemantauan Dan Kontrol Industri Skala Besar." },
  { "en": "Apa Itu RTU (Remote Terminal Unit) Dalam SCADA?", "id": "Perangkat Lapangan Pengumpul Data, Eksekusi Perintah." },
  { "en": "Apa Itu HMI (Human-Machine Interface) Dalam SCADA?", "id": "Tampilan Grafis Operator Memantau Sistem." },
  { "en": "Apa Itu Perekam Data (Data Logger)?", "id": "Perangkat Elektronik Perekam Data Seiring Waktu." },
  { "en": "Apa Itu Prinsip Dualitas Dalam Teori Rangkaian?", "id": "Hubungan Matematis Antara Pasangan Besaran Listrik." },
  { "en": "Apa Bunyi Teorema Tellegen?", "id": "Jumlah Total Daya Sesaat Semua Komponen Adalah Nol." },
  { "en": "Apa Bunyi Teorema Resiprositas (Reciprocity)?", "id": "Rasio Eksitasi-Respon Tetap Jika Posisi Ditukar." },
  { "en": "Apa Itu Parameter ABCD Untuk Jaringan Dua Port?", "id": "Parameter Transmisi Untuk Menganalisis Jaringan Bertingkat." },
  { "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Standby (Offline)?", "id": "Beralih Ke Baterai Saat Listrik Utama Padam." },
  { "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Line-Interactive?", "id": "Mengoreksi Tegangan Rendah/Tinggi Tanpa Baterai." },
  { "en": "Apa Itu UPS (Uninterruptible Power Supply) Tipe Online (Double-Conversion)?", "id": "Selalu Memberi Daya Melalui Inverter, Tanpa Jeda." },
  { "en": "Apa Itu Topologi Boost PFC (Power Factor Correction)?", "id": "Menaikkan Tegangan DC Sambil Memperbaiki Faktor Daya." },
  { "en": "Apa Itu Rangkaian Snubber RCD?", "id": "Rangkaian Peredam Menggunakan Resistor, Kapasitor, Dioda." },
  { "en": "Apa Bunyi Hukum Sirkuit Ampere?", "id": "Medan Magnet Berhubungan Dengan Arus Listrik Tertutup." },
  { "en": "Apa Bunyi Hukum Induksi Faraday?", "id": "Perubahan Fluks Magnet Menginduksi Tegangan Listrik." },
  { "en": "Apa Itu Hukum Lenz?", "id": "Arah Arus Induksi Selalu Melawan Perubahan Fluks." },
  { "en": "Apa Bunyi Hukum Gauss Untuk Listrik?", "id": "Fluks Listrik Total Berbanding Lurus Muatan Tertutup." },
  { "en": "Apa Kepanjangan SoC (System on a Chip)?", "id": "Sistem Dalam Sebuah Chip." },
  { "en": "Apa Isi Dari SoC (System on a Chip)?", "id": "Mengintegrasikan Prosesor, Memori, Periferal Dalam Satu IC." },
  { "en": "Apa Kepanjangan ASIP (Application-Specific Instruction-set Processor)?", "id": "Prosesor Set Instruksi Spesifik Aplikasi." },
  { "en": "Apa Itu Unit MAC (Multiply-Accumulate) Dalam DSP?", "id": "Perangkat Keras Untuk Operasi Perkalian-Akumulasi Cepat." },
  { "en": "Apa Itu Mobilitas Pembawa Muatan?", "id": "Kemudahan Pembawa Muatan Bergerak Dalam Material." },
  { "en": "Apa Satuan Mobilitas Pembawa Muatan?", "id": "Meter Kuadrat Per Volt-detik (m²/Vs)." },
  { "en": "Apa Itu Arus Hanyut (Drift Current)?", "id": "Aliran Muatan Akibat Pengaruh Medan Listrik." },
  { "en": "Apa Hubungan Einstein Dalam Semikonduktor?", "id": "Menghubungkan Koefisien Difusi Dengan Mobilitas Muatan." },
  { "en": "Apa Beda BER (Bit Error Rate) Dan SER (Symbol Error Rate)?", "id": "SER Mengukur Error Simbol, BER Mengukur Error Bit." },
  { "en": "Apa Itu Ekualisasi (Equalization) Dalam Komunikasi?", "id": "Mengkompensasi Distorsi Yang Diakibatkan Oleh Kanal." },
  { "en": "Parameter Apa Diukur Dari Diagram Mata?", "id": "Jitter, Noise Margin, Dan Distorsi Antar-Simbol." },
  { "en": "Apa Itu Efisiensi Antena?", "id": "Rasio Daya Yang Dipancarkan Terhadap Daya Input." },
  { "en": "Apa Beda Direktivitas Dan Penguatan Antena?", "id": "Penguatan Memperhitungkan Efisiensi, Direktivitas Tidak." },
  { "en": "Apa Itu Lebar Sorotan (Beamwidth) Antena?", "id": "Lebar Sudut Sorotan Utama Pancaran Antena." },
  { "en": "Apa Itu Rasio Depan-Belakang (Front-to-Back Ratio)?", "id": "Rasio Kekuatan Sinyal Arah Depan Terhadap Belakang." },
  { "en": "Apa Itu Keterkontrolan (Controllability) Sistem Kontrol?", "id": "Kemampuan Input Menggerakkan Sistem Ke Keadaan Apapun." },
  { "en": "Apa Itu Keteramatan (Observability) Sistem Kontrol?", "id": "Kemampuan Menentukan Keadaan Internal Dari Output." },
  { "en": "Apa Itu Tipe Sistem Kontrol (Tipe 0, 1, 2)?", "id": "Jumlah Integrator Dalam Fungsi Transfer Loop Terbuka." },
  { "en": "Apa Itu Error Keadaan Tunak (Steady-State Error)?", "id": "Perbedaan Antara Output, Referensi Setelah Waktu Lama." },
  { "en": "Bentuk Umum Inti Ferit Apa Saja?", "id": "E, I, U, Pot, Dan Toroidal." },
  { "en": "Apa Itu Resistor Komposisi Karbon?", "id": "Resistor Dibuat Dari Campuran Karbon Dan Pengikat." },
  { "en": "Apa Itu Resistor Film Logam (Metal Film)?", "id": "Resistor Dibuat Dengan Lapisan Tipis Logam." },
  { "en": "Mana Yang Lebih Presisi, Karbon Atau Film Logam?", "id": "Resistor Film Logam Jauh Lebih Presisi." },
  { "en": "Apa Itu Kapasitansi Miller?", "id": "Kapasitansi Efektif Antara Input-Output Amplifier." },
  { "en": "Apa Itu Efek Early Pada Transistor Bipolar?", "id": "Variasi Lebar Basis Efektif Akibat Tegangan Kolektor." },
  { "en": "Apa Itu Beta Atau hFE Transistor Bipolar?", "id": "Penguatan Arus DC Dari Basis Ke Kolektor." },
  { "en": "Apa Itu Alpha Transistor Bipolar?", "id": "Rasio Arus Kolektor Terhadap Arus Emitor." },
  { "en": "Apa Itu Daerah Cutoff Transistor?", "id": "Kondisi Transistor Mati (Tidak Ada Arus Kolektor)." },
  { "en": "Apa Itu Daerah Aktif Transistor?", "id": "Kondisi Transistor Bekerja Sebagai Amplifier." },
  { "en": "Apa Itu Daerah Saturasi Transistor?", "id": "Kondisi Transistor Jenuh (Seperti Sakelar Tertutup)." },
  { "en": "Apa Itu Garis Beban (Load Line) DC Transistor?", "id": "Garis Pada Kurva Representasi Rangkaian Eksternal." },
  { "en": "Apa Itu Titik Q (Quiescent Point)?", "id": "Titik Operasi DC Transistor Tanpa Sinyal Input." },
  { "en": "Apa Itu Bias Pembagi Tegangan?", "id": "Metode Pembiasan Transistor Bipolar Yang Stabil." },
  { "en": "Apa Itu Pengikut Emitor (Common Collector)?", "id": "Konfigurasi Amplifier Dengan Penguatan Tegangan Hampir Satu." },
  { "en": "Apa Karakteristik Konfigurasi Common Emitter?", "id": "Penguatan Arus Dan Tegangan Tinggi." },
  { "en": "Apa Karakteristik Konfigurasi Common Base?", "id": "Penguatan Tegangan Tinggi, Penguatan Arus Rendah." },
  { "en": "Apa Itu Thyristor GTO (Gate Turn-Off)?", "id": "Jenis Thyristor Yang Dapat Dimatikan Melalui Gerbang." },
  { "en": "Apa Itu IGBT (Insulated Gate Bipolar Transistor)?", "id": "Menggabungkan Keuntungan MOSFET Dan Transistor Bipolar." },
  { "en": "Apa Itu Safe Operating Area (SOA)?", "id": "Kondisi Tegangan, Arus Di Mana Perangkat Beroperasi Aman." },
  { "en": "Apa Itu Derating Termal (Thermal Derating)?", "id": "Mengurangi Kemampuan Daya Perangkat Pada Suhu Tinggi." },
  { "en": "Apa Itu Resistansi Termal (Thermal Resistance)?", "id": "Ukuran Hambatan Aliran Panas Dari Perangkat." },
  { "en": "Apa Satuan Resistansi Termal?", "id": "Derajat Celcius Per Watt (°C/W)." },
  { "en": "Apa Itu Surface Mount Device (SMD)?", "id": "Nama Lain Komponen Untuk Teknologi SMT." },
  { "en": "Apa Arti Kode Ukuran Paket SMD (Contoh: 0805)?", "id": "Menunjukkan Dimensi Komponen Dalam Seper seratus Inci." },
  { "en": "Apa Itu Printed Circuit Board Assembly (PCBA)?", "id": "PCB Setelah Semua Komponen Solder Terpasang." },
  { "en": "Apa Itu Footprint Komponen Pada PCB?", "id": "Pola Landasan Solder Untuk Pemasangan Komponen." },
  { "en": "Apa Itu Annular Ring Pada PCB?", "id": "Cincin Tembaga Di Sekitar Lubang Via." },
  { "en": "Apa Itu Tenting Via?", "id": "Menutup Lubang Via Dengan Lapisan Solder Mask." },
  { "en": "Apa Itu Design Rule Check (DRC)?", "id": "Pengecekan Otomatis Desain PCB Terhadap Aturan Manufaktur." },
  { "en": "Apa Itu Electrical Rule Check (ERC)?", "id": "Pengecekan Konektivitas Listrik Dalam Rangkaian Skematik." },
  { "en": "Apa Itu Netlist?", "id": "Deskripsi Tekstual Konektivitas Dalam Rangkaian Elektronik." },
  { "en": "Apa Itu Pengambilan Skematik (Schematic Capture)?", "id": "Proses Menggambar Diagram Sirkuit Menggunakan Perangkat Lunak." },
  { "en": "Apa Itu Automatic Test Pattern Generation (ATPG)?", "id": "Menghasilkan Pola Uji Untuk Sirkuit Digital." },
  { "en": "Apa Itu Built-In Self-Test (BIST)?", "id": "Sirkuit Tambahan Di Dalam Chip Untuk Menguji Diri." },
  { "en": "Apa Itu Silicon Debug?", "id": "Proses Debugging Dan Verifikasi Chip Silikon Fisik." },
  { "en": "Apa Itu Sintesis Logika (Logic Synthesis)?", "id": "Proses Mengubah Deskripsi RTL Menjadi Gerbang Logika." },
  { "en": "Apa Kepanjangan RTL (Register-Transfer Level)?", "id": "Tingkat Transfer Antar Register." },
  { "en": "Apa Itu Place and Route?", "id": "Proses Menempatkan, Menghubungkan Gerbang Logika Di Chip." },
  { "en": "Apa Itu Tape-Out?", "id": "Tahap Akhir Pengiriman Desain IC Ke Pabrik." },
  { "en": "Apa Itu Semiconductor Foundry?", "id": "Pabrik Yang Memproduksi Desain Chip Pihak Lain." },
  { "en": "Apa Itu Perusahaan Semikonduktor Fabless?", "id": "Perusahaan Desain Chip Tanpa Pabrik Sendiri." },
  { "en": "Apa Itu Integrated Device Manufacturer (IDM)?", "id": "Perusahaan Yang Mendesain Dan Memproduksi Chip Sendiri." },
  { "en": "Apa Itu Hukum Moore (Moore's Law)?", "id": "Prediksi Jumlah Transistor Chip Berlipat Ganda Periodik." },
  { "en": "Apa Itu Penskalaan Dennard (Dennard Scaling)?", "id": "Aturan Penskalaan Menjaga Kepadatan Daya Konstan." },
  { "en": "Apa Itu Amplifier Kelas A?", "id": "Transistor Output Selalu Konduksi 100% Siklus." },
  { "en": "Apa Itu Amplifier Kelas B?", "id": "Setiap Transistor Output Konduksi 50% Siklus." },
  { "en": "Apa Itu Distorsi Crossover?", "id": "Distorsi Pada Amplifier Kelas B Saat Transistor Bergantian." },
  { "en": "Apa Itu Amplifier Jembatan (Bridged Amplifier)?", "id": "Menggunakan Dua Amplifier Untuk Menggerakkan Satu Beban." },
  { "en": "Apa Tujuan Amplifier Jembatan?", "id": "Meningkatkan Daya Output Hingga Empat Kali Lipat." },
  { "en": "Apa Itu Faktor Redaman (Damping Factor)?", "id": "Kemampuan Amplifier Mengontrol Gerakan Kerucut Speaker." },
  { "en": "Apa Itu Headroom Dalam Audio?", "id": "Ruang Antara Level Sinyal Normal Dan Kliping." },
  { "en": "Apa Itu Kliping (Clipping) Sinyal?", "id": "Distorsi Akibat Amplitudo Sinyal Melebihi Batas Maksimum." },
  { "en": "Apa Itu Laju Slew (Slew Rate)?", "id": "Laju Perubahan Tegangan Output Maksimum Amplifier." },
  { "en": "Apa Itu Rasio Penolakan Common-Mode (CMRR)?", "id": "Kemampuan Amplifier Menolak Sinyal Sama Di Kedua Input." },
  { "en": "Apa Itu Amplifier Error?", "id": "Op-Amp Dalam Loop Umpan Balik Catu Daya." },
  { "en": "Apa Itu Regulator Shunt?", "id": "Regulator Penjaga Tegangan Dengan Mengalihkan Arus." },
  { "en": "Sebutkan Contoh Regulator Shunt?", "id": "Dioda Zener, Dan IC TL431." },
  { "en": "Apa Itu Tegangan Tembus Balik (Reverse Breakdown)?", "id": "Tegangan Mundur Penyebab Arus Besar Di Dioda." },
  { "en": "Apa Itu Arus Bocor Balik (Reverse Leakage)?", "id": "Arus Kecil Mengalir Saat Dioda Dibias Mundur." },
  { "en": "Apa Itu Kapasitansi Difusi?", "id": "Kapasitansi Pada Dioda Saat Dibias Maju." },
  { "en": "Apa Itu Kapasitansi Transisi (Deplesi)?", "id": "Kapasitansi Pada Dioda Saat Dibias Mundur." },
  { "en": "Apa Itu Waktu Pemulihan Mundur (Reverse Recovery Time)?", "id": "Waktu Dioda Berhenti Konduksi Setelah Bias Maju." },
  { "en": "Apa Itu Dioda Step Recovery?", "id": "Dioda Dengan Transisi Pemulihan Mundur Sangat Cepat." },
  { "en": "Apa Itu Bidang Ground (Ground Plane) Pada PCB?", "id": "Lapisan Tembaga Luas Yang Terhubung Ke Ground." },
  { "en": "Apa Fungsi Bidang Ground (Ground Plane)?", "id": "Mengurangi Derau, Impedansi, Menyediakan Jalur Balik Arus." },
  { "en": "Apa Itu Bidang Daya (Power Plane) Pada PCB?", "id": "Lapisan Tembaga Luas Untuk Distribusi Catu Daya." },
  { "en": "Apa Itu PCB Multi-Lapis (Multi-Layer PCB)?", "id": "PCB Dengan Lebih Dari Dua Lapisan Tembaga." },
  { "en": "Apa Itu Transformasi Y-Δ (Wye-Delta)?", "id": "Konversi Matematis Antara Rangkaian Konfigurasi Y Dan Δ." },
  { "en": "Kapan Transformasi Y-Δ (Wye-Delta) Digunakan?", "id": "Untuk Menyederhanakan Rangkaian Jembatan Yang Kompleks." },
  { "en": "Apa Itu Transformasi Sumber (Source Transformation)?", "id": "Mengubah Sumber Tegangan Seri Menjadi Sumber Arus Paralel." },
  { "en": "Apa Sifat Linearitas Dalam Rangkaian?", "id": "Respon Jumlah Input Adalah Jumlah Respon Individual." },
  { "en": "Apa Itu Pelepasan Beban (Load Shedding)?", "id": "Pemutusan Beban Listrik Sengaja Saat Darurat." },
  { "en": "Apa Tujuan Pelepasan Beban (Load Shedding)?", "id": "Mencegah Keruntuhan Total Sistem Tenaga Listrik." },
  { "en": "Apa Kepanjangan SVC (Static VAR Compensator)?", "id": "Kompensator VAR (Volt-Ampere Reactive) Statis." },
  { "en": "Apa Kepanjangan STATCOM (Static Synchronous Compensator)?", "id": "Kompensator Sinkron Statis." },
  { "en": "Apa Fungsi Perangkat FACTS (Flexible AC Transmission Systems)?", "id": "Meningkatkan Stabilitas Tegangan Dan Aliran Daya." },
  { "en": "Apa Itu Glitch Dalam Rangkaian Digital?", "id": "Pulsa Sesaat Tidak Diinginkan Akibat Penundaan Gerbang." },
  { "en": "Apa Itu Diagram Waktu (Timing Diagram)?", "id": "Grafik Yang Menunjukkan Hubungan Waktu Sinyal Digital." },
  { "en": "Apa Itu Arus Sirkuit Pendek (Short-Circuit Current) Sel Surya?", "id": "Arus Maksimum Saat Terminal Terhubung Singkat." },
  { "en": "Apa Itu Tegangan Sirkuit Terbuka (Open-Circuit Voltage) Sel Surya?", "id": "Tegangan Maksimum Saat Tidak Ada Beban." },
  { "en": "Apa Itu Faktor Pengisian (Fill Factor) Sel Surya?", "id": "Ukuran Kualitas Kinerja Sel Surya." },
  { "en": "Apa Itu Titik Daya Maksimum (Maximum Power Point)?", "id": "Titik Operasi Sel Surya Output Daya Maksimal." },
  { "en": "Apa Kepanjangan MPPT (Maximum Power Point Tracking)?", "id": "Pelacakan Titik Daya Maksimum." },
  { "en": "Apa Fungsi MPPT (Maximum Power Point Tracking)?", "id": "Menjaga Sel Surya Beroperasi Pada Efisiensi Puncak." },
  { "en": "Apa Itu Frekuensi Resonansi Diri (Self-Resonant Frequency)?", "id": "Frekuensi Di Mana Komponen Pasif Beresonansi." },
  { "en": "Di Atas Frekuensi Resonansi Diri, Induktor Bertindak Seperti?", "id": "Kapasitor." },
  { "en": "Di Atas Frekuensi Resonansi Diri, Kapasitor Bertindak Seperti?", "id": "Induktor." },
  { "en": "Apa Itu Pengukuran Empat Titik (Four-Point Probe)?", "id": "Metode Pengukuran Resistivitas Lapisan Tipis." },
  { "en": "Apa Itu Resolution Bandwidth (RBW) Spectrum Analyzer?", "id": "Mengatur Kemampuan Membedakan Sinyal Frekuensi Berdekatan." },
  { "en": "Apa Itu Video Bandwidth (VBW) Spectrum Analyzer?", "id": "Menghaluskan Tampilan Spektrum Untuk Mengurangi Derau." },
  { "en": "Apa Itu Arus Perpindahan (Displacement Current)?", "id": "Arus Yang Timbul Akibat Perubahan Medan Listrik." },
  { "en": "Di Mana Arus Perpindahan (Displacement Current) Ada?", "id": "Di Dalam Kapasitor Dan Ruang Hampa." },
  { "en": "Apa Kepanjangan NFC (Near-Field Communication)?", "id": "Komunikasi Medan Dekat." },
  { "en": "Bagaimana Prinsip Kerja NFC (Near-Field Communication)?", "id": "Menggunakan Induksi Magnetik Antara Dua Kumparan Loop." },
  { "en": "Apa Itu Pembatalan Kutub-Nol (Pole-Zero Cancellation)?", "id": "Kondisi Di Mana Kutub Dan Nol Saling Menghilangkan." },
  { "en": "Apa Itu Diagram Nichols (Nichols Chart)?", "id": "Plot Penguatan Terhadap Fasa Dalam Sistem Kontrol." },
  { "en": "Apa Itu Panelisasi PCB?", "id": "Menggabungkan Beberapa Desain PCB Menjadi Satu Panel." },
  { "en": "Mengapa Panelisasi PCB Dilakukan?", "id": "Untuk Efisiensi Proses Perakitan Otomatis." },
  { "en": "Apa Itu Desain Untuk Manufakturabilitas (DFM)?", "id": "Mendesain Produk Agar Mudah Untuk Diproduksi." },
  { "en": "Apa Kepanjangan LOTO (Lockout-Tagout)?", "id": "Kunci Keluar-Tandai Keluar." },
  { "en": "Apa Tujuan Prosedur LOTO (Lockout-Tagout)?", "id": "Mencegah Pelepasan Energi Berbahaya Saat Perawatan." },
  { "en": "Apa Itu Busur Api Listrik (Arc Flash)?", "id": "Ledakan Energi Akibat Gangguan Busur Api Listrik." },
  { "en": "Apa Kepanjangan APD (Alat Pelindung Diri)?", "id": "Alat Pelindung Diri." },
  { "en": "Apa Itu Dioda Schottky?", "id": "Dioda Logam-Semikonduktor Penurunan Tegangan Rendah." },
  { "en": "Apa Kelemahan Dioda Schottky?", "id": "Arus Bocor Balik Lebih Tinggi." },
  { "en": "Apa Itu Efek Longsoran (Avalanche Effect)?", "id": "Multiplikasi Pembawa Muatan Dalam Medan Listrik Kuat." },
  { "en": "Apa Itu Efek Zener?", "id": "Mekanisme Tembus Akibat Tunneling Kuantum." },
  { "en": "Mana Yang Terjadi Pada Tegangan Lebih Rendah?", "id": "Efek Zener." },
  { "en": "Apa Itu Topologi Konverter Zeta?", "id": "Konverter DC-DC Non-inverting Buck-Boost." },
  { "en": "Apa Itu Resistor Film Tebal (Thick Film)?", "id": "Dibuat Dengan Menempelkan Pasta Resistif Ke Substrat." },
  { "en": "Apa Itu Resistor Film Tipis (Thin Film)?", "id": "Dibuat Dengan Deposisi Vakum Material Resistif." },
  { "en": "Mana Yang Toleransinya Lebih Ketat, Film Tebal Atau Tipis?", "id": "Resistor Film Tipis." },
  { "en": "Apa Itu Resistor Gulungan Kawat (Wirewound)?", "id": "Dibuat Melilitkan Kawat Resistif Di Sekitar Inti." },
  { "en": "Apa Keuntungan Resistor Gulungan Kawat (Wirewound)?", "id": "Kemampuan Daya Tinggi Dan Presisi." },
  { "en": "Apa Itu Sumber Arus Terkendali Tegangan (VCCS)?", "id": "Sumber Arus Yang Besarnya Dikontrol Tegangan." },
  { "en": "Apa Itu Sumber Tegangan Terkendali Tegangan (VCVS)?", "id": "Sumber Tegangan Yang Besarnya Dikontrol Tegangan." },
  { "en": "Apa Itu Sumber Arus Terkendali Arus (CCCS)?", "id": "Sumber Arus Yang Besarnya Dikontrol Arus." },
  { "en": "Apa Itu Sumber Tegangan Terkendali Arus (CCVS)?", "id": "Sumber Tegangan Yang Besarnya Dikontrol Arus." },
  { "en": "Apa Saja Karakteristik Op-Amp Ideal?", "id": "Penguatan, Impedansi Input Tak Terhingga." },
  { "en": "Apa Itu Produk Gain-Bandwidth Konstan?", "id": "Hasil Kali Penguatan Dan Bandwidth Selalu Konstan." },
  { "en": "Apa Itu Kepadatan Spektral Derau?", "id": "Kepadatan Derau Per Satuan Bandwidth." },
  { "en": "Apa Itu Derau 1/f (Flicker Noise)?", "id": "Jenis Derau Dominan Pada Frekuensi Rendah." },
  { "en": "Apa Itu Derau Tembak (Shot Noise)?", "id": "Derau Akibat Sifat Diskret Pembawa Muatan." },
  { "en": "Apa Itu Derau Termal (Johnson-Nyquist Noise)?", "id": "Derau Akibat Agitasi Termal Pembawa Muatan." },
  { "en": "Apa Itu Derau Letupan (Popcorn Noise)?", "id": "Transisi Acak Tiba-Tiba Antara Level Tegangan." },
  { "en": "Apa Itu Total Harmonic Distortion plus Noise (THD+N)?", "id": "Ukuran Gabungan Distorsi Harmonik Dan Derau." },
  { "en": "Apa Itu Signal-to-noise and Distortion Ratio (SINAD)?", "id": "Rasio Daya Sinyal Terhadap Semua Konten Lainnya." },
  { "en": "Apa Itu Spurious Free Dynamic Range (SFDR)?", "id": "Rentang Dinamis Sinyal Bebas Dari Komponen Spurious." },
  { "en": "Apa Itu FinFET (Fin Field-Effect Transistor)?", "id": "Jenis Transistor Multi-Gerbang Non-Planar." },
  { "en": "Apa Tujuan Desain FinFET?", "id": "Mengurangi Arus Bocor, Meningkatkan Kontrol Kanal." },
  { "en": "Apa Itu Gate-All-Around (GAA) FET?", "id": "Transistor Dengan Gerbang Mengelilingi Kanal Sepenuhnya." },
  { "en": "Apa Itu Wafer Bumping?", "id": "Proses Penambahan Bola Solder Ke Wafer." },
  { "en": "Apa Itu Perakitan Flip-Chip?", "id": "Metode Pemasangan Die Sisi Aktif Menghadap Bawah." },
  { "en": "Apa Itu Underfill Dalam Perakitan Flip-Chip?", "id": "Epoksi Penguat Sambungan Solder." },
  { "en": "Apa Itu Ikatan Kawat (Wire Bonding)?", "id": "Menghubungkan Die Ke Paket Menggunakan Kawat Tipis." },
  { "en": "Bahan Apa Yang Digunakan Untuk Ikatan Kawat?", "id": "Emas (Au) Atau Aluminium (Al)." },
  { "en": "Apa Itu Pengemasan IC (Integrated Circuit)?", "id": "Enklosur Pelindung Yang Mengelilingi Die Sirkuit." },
  { "en": "Apa Itu Ball Grid Array (BGA)?", "id": "Paket Pemasangan Permukaan Dengan Bola Solder." },
  { "en": "Apa Itu Quad Flat Package (QFP)?", "id": "Paket Pemasangan Permukaan Kaki Di Empat Sisi." },
  { "en": "Apa Itu Dual In-line Package (DIP)?", "id": "Paket Through-hole Dua Baris Pin Paralel." },
  { "en": "Apa Itu Thermal Pad (Slug) Pada Paket IC?", "id": "Area Logam Transfer Panas Ke PCB." },
  { "en": "Apa Itu Substrat PCB?", "id": "Material Dasar Isolasi Dari Papan Sirkuit." },
  { "en": "Apa Material Substrat PCB Paling Umum?", "id": "FR-4 (Flame Retardant 4)." },
  { "en": "Apa Itu Prepreg Dalam PCB Multi-lapis?", "id": "Lapisan Perekat Pengikat Lapisan PCB Bersama." },
  { "en": "Apa Itu Automatic Optical Inspection (AOI)?", "id": "Inspeksi Visual Otomatis Mendeteksi Cacat PCB." },
  { "en": "Apa Itu X-Ray Inspection (AXI)?", "id": "Inspeksi Untuk Memeriksa Sambungan Solder Tersembunyi." },
  { "en": "Apa Itu Jembatan Solder (Solder Bridge)?", "id": "Hubungan Solder Tidak Diinginkan Antara Dua Titik." },
  { "en": "Apa Itu Bola Solder (Solder Ball)?", "id": "Bola Kecil Solder Menempel Di Permukaan PCB." },
  { "en": "Apa Itu Efek Batu Nisan (Tombstoning)?", "id": "Cacat Komponen SMD Berdiri Di Satu Ujung." },
  { "en": "Apa Itu Pembasahan (Wetting) Dalam Proses Solder?", "id": "Kemampuan Solder Cair Mengalir Dan Melekat." },
  { "en": "Apa Itu Fluks (Flux) Dalam Solder?", "id": "Bahan Kimia Pembersih Meningkatkan Proses Solder." },
  { "en": "Apa Itu Solder Bebas Timbal (Lead-Free)?", "id": "Solder Yang Tidak Mengandung Timbal (Pb)." },
  { "en": "Mengapa Solder Bebas Timbal Digunakan?", "id": "Alasan Kesehatan Dan Lingkungan (Direktif RoHS)." },
  { "en": "Apa Itu Hot Air Solder Leveling (HASL)?", "id": "Proses Finishing Permukaan PCB." },
  { "en": "Apa Itu Electroless Nickel Immersion Gold (ENIG)?", "id": "Proses Finishing Permukaan PCB Kualitas Tinggi." },
  { "en": "Apa Itu Impedansi Terkontrol (Controlled Impedance) Pada PCB?", "id": "Desain Jejak PCB Untuk Impedansi Karakteristik Tertentu." },
  { "en": "Mengapa Impedansi Terkontrol Penting?", "id": "Untuk Sinyal Frekuensi Tinggi Menjaga Integritas." },
  { "en": "Apa Itu Microstrip?", "id": "Jejak PCB Di Lapisan Luar Dengan Bidang Ground." },
  { "en": "Apa Itu Stripline?", "id": "Jejak PCB Di Lapisan Dalam Antara Dua Bidang Ground." },
  { "en": "Mana Yang Lebih Tahan Radiasi EMI? Microstrip Atau Stripline?", "id": "Stripline." },
  { "en": "Apa Itu Daerah Gandengan (Coupling Region) Directional Coupler?", "id": "Daerah Di Mana Energi Digandengkan Antar Jalur." },
  { "en": "Apa Itu Isolasi (Isolation) Dalam Directional Coupler?", "id": "Ukuran Seberapa Terisolasi Port Terisolasi." },
  { "en": "Apa Itu Direktifitas (Directivity) Dalam Directional Coupler?", "id": "Kemampuan Membedakan Gelombang Maju Dan Mundur." },
  { "en": "Apa Itu Pembagi Daya (Power Divider)?", "id": "Membagi Sinyal Input Menjadi Beberapa Sinyal Output." },
  { "en": "Apa Itu Penggabung Daya (Power Combiner)?", "id": "Menggabungkan Beberapa Sinyal Input Menjadi Satu Output." },
  { "en": "Apa Itu Quadrature Hybrid Coupler?", "id": "Coupler 90 Derajat Pembagi Daya Sama Rata." },
  { "en": "Apa Itu Rat-Race Coupler?", "id": "Coupler Hibrida 180 Derajat Berbentuk Cincin." },
  { "en": "Apa Itu Konverter Interleaved?", "id": "Menggabungkan Beberapa Konverter Paralel Dengan Pergeseran Fasa." },
  { "en": "Apa Keuntungan Konverter Interleaved?", "id": "Mengurangi Riak Arus Input Dan Output." },
  { "en": "Apa Itu Inverter Multilevel?", "id": "Inverter Yang Menghasilkan Output Tegangan Bertingkat." },
  { "en": "Apa Keuntungan Inverter Multilevel?", "id": "Distorsi Harmonik Rendah, Cocok Untuk Tegangan Tinggi." },
  { "en": "Apa Itu Rangkaian Sinkronisasi (Synchronizer)?", "id": "Pencegah Metastabilitas Saat Sinyal Melintasi Domain Clock." },
  { "en": "Apa Itu Buffer FIFO (First-In-First-Out)?", "id": "Memori Transfer Data Antara Domain Clock Berbeda." },
  { "en": "Apa Penyebab Utama Ground Bounce?", "id": "Induktansi Parasitik Pada Jalur Ground." },
  { "en": "Apa Itu Jaringan Distribusi Daya (PDN)?", "id": "Seluruh Jaringan Penghantar Daya Pada PCB." },
  { "en": "Apa Itu Impedansi PDN (Power Distribution Network)?", "id": "Impedansi Jaringan Catu Daya Pada Frekuensi Tertentu." },
  { "en": "Apa Fungsi Kapasitor Dekopling (Decoupling Capacitor)?", "id": "Menyediakan Arus Transien Cepat Lokal Untuk IC." },
  { "en": "Apa Kepanjangan SOI (Silicon on Insulator)?", "id": "Silikon Di Atas Isolator." },
  { "en": "Apa Keuntungan Teknologi SOI (Silicon on Insulator)?", "id": "Mengurangi Kapasitansi Parasitik Dan Arus Bocor." },
  { "en": "Apa Itu Silikon Tegang (Strained Silicon)?", "id": "Teknik Peregangan Kisi Silikon Meningkatkan Mobilitas Muatan." },
  { "en": "Apa Itu Dielektrik High-k?", "id": "Material Konstanta Dielektrik Tinggi Pengganti SiO2." },
  { "en": "Apa Tujuan Penggunaan Dielektrik High-k?", "id": "Mengurangi Arus Bocor Gerbang Pada Transistor." },
  { "en": "Apa Itu Pembagi Daya Wilkinson?", "id": "Jenis Pembagi Daya Tiga Port Yang Terisolasi." },
  { "en": "Apa Itu Lange Coupler?", "id": "Coupler Kuadratur Empat Port Untuk Aplikasi Microwave." },
  { "en": "Apa Itu Pengamat Keadaan (State Observer)?", "id": "Model Estimasi Keadaan Internal Sistem Dari Pengukuran." },
  { "en": "Apa Itu Teknik Guarding Dalam Pengukuran?", "id": "Mencegah Arus Bocor Mempengaruhi Pengukuran Sensitif." },
  { "en": "Apa Itu Pengkodean Trellis (Trellis Coding)?", "id": "Teknik Pengkodean Kanal Yang Menggabungkan Modulasi." },
  { "en": "Apa Itu Algoritma Viterbi?", "id": "Algoritma Untuk Mendekode Kode Konvolusional Dan Trellis." },
  { "en": "Apa Itu Batas Shannon (Shannon Limit)?", "id": "Batas Atas Teoritis Laju Data Bebas Error." },
  { "en": "Apa Itu Pengeboran Balik (Back-drilling) Pada PCB?", "id": "Menghilangkan Sisa Barel Via Yang Tidak Digunakan." },
  { "en": "Apa Tujuan Pengeboran Balik (Back-drilling)?", "id": "Meningkatkan Integritas Sinyal Mengurangi Pantulan." },
  { "en": "Apa Itu Teardrops Pada PCB?", "id": "Tambahan Tembaga Di Sambungan Jejak Dan Pad." },
  { "en": "Apa Fungsi Teardrops?", "id": "Meningkatkan Kekuatan Mekanis Dan Mencegah Retak." },
  { "en": "Apa Beda Pad SMD (Solder Mask Defined) Dan NSMD?", "id": "Bukaan Solder Mask Mendefinisikan Pad SMD." },
  { "en": "Mana Yang Lebih Disukai Untuk BGA, SMD Atau NSMD?", "id": "Pad NSMD (Non-Solder Mask Defined)." },
  { "en": "Apa Itu Permeabilitas Magnetik (μ)?", "id": "Ukuran Kemampuan Material Mendukung Medan Magnet." },
  { "en": "Apa Itu Permitivitas Listrik (ε)?", "id": "Ukuran Kemampuan Material Menentang Medan Listrik." },
  { "en": "Apa Itu Suseptibilitas Magnetik?", "id": "Ukuran Seberapa Besar Material Menjadi Magnet." },
  { "en": "Apa Itu Material Diamagnetik?", "id": "Material Yang Lemah Menolak Medan Magnet Eksternal." },
  { "en": "Apa Itu Material Paramagnetik?", "id": "Material Yang Lemah Tertarik Medan Magnet Eksternal." },
  { "en": "Apa Itu Material Feromagnetik?", "id": "Material Yang Sangat Kuat Tertarik Medan Magnet Eksternal." },
  { "en": "Apa Itu Dioda Terowongan Resonan?", "id": "Dioda Kuantum Menunjukkan Resistansi Diferensial Negatif." },
  { "en": "Apa Itu Efek Gunn?", "id": "Timbulnya Osilasi Frekuensi Tinggi Pada Semikonduktor Tertentu." },
  { "en": "Apa Itu Resistansi Diferensial Negatif (NDR)?", "id": "Kondisi Arus Menurun Saat Tegangan Dinaikkan." },
  { "en": "Komponen Apa Yang Menunjukkan NDR (Negative Differential Resistance)?", "id": "Dioda Tunnel, Dan Dioda Gunn." },
  { "en": "Apa Itu Termopil (Thermopile)?", "id": "Beberapa Termokopel Terhubung Seri Untuk Sensitivitas Tinggi." },
  { "en": "Apa Itu Pendingin Peltier (TEC)?", "id": "Pompa Panas Solid-State Berbasis Efek Peltier." },
  { "en": "Apa Itu Resonator Keramik?", "id": "Komponen Pembangkit Frekuensi Alternatif Kristal." },
  { "en": "Mana Yang Lebih Akurat, Resonator Keramik Atau Kristal?", "id": "Kristal Kuarsa (Quartz Crystal)." },
  { "en": "Apa Itu Pelemahan (Attenuator)?", "id": "Rangkaian Pasif Untuk Mengurangi Amplitudo Sinyal." },
  { "en": "Apa Itu Pelemahan Bertingkat (Step Attenuator)?", "id": "Pelemah Dengan Nilai Atenuasi Yang Dapat Diubah." },
  { "en": "Apa Itu Penggeser Fasa (Phase Shifter)?", "id": "Rangkaian Untuk Mengubah Fasa Sinyal." },
  { "en": "Apa Itu Filter Tala Varactor?", "id": "Filter Yang Frekuensi Pusatnya Diatur Oleh Tegangan." },
  { "en": "Apa Itu Osilator Tala YIG (Yttrium Iron Garnet)?", "id": "Osilator Gelombang Mikro Dengan Penalaan Magnetik." },
  { "en": "Apa Itu Resonator Dielektrik (DR)?", "id": "Potongan Keramik Beresonansi Pada Frekuensi Mikro." },
  { "en": "Apa Itu Conveyor Arus (Current Conveyor)?", "id": "Blok Bangunan Sirkuit Analog Alternatif Op-Amp." },
  { "en": "Apa Itu Amplifier Transkonduktansi Operasional (OTA)?", "id": "Amplifier Dengan Output Arus Terkendali Tegangan." },
  { "en": "Apa Itu Pengali Empat Kuadran?", "id": "Pengali Analog Yang Bekerja Dengan Empat Polaritas." },
  { "en": "Apa Itu CORDIC (Coordinate Rotation Digital Computer)?", "id": "Algoritma Perhitungan Fungsi Trigonometri Secara Digital." },
  { "en": "Apa Itu Osilator Terkendali Numerik (NCO)?", "id": "Pembangkit Sinyal Digital Presisi Frekuensi Tinggi." },
  { "en": "Apa Itu Direct Digital Synthesizer (DDS)?", "id": "Menggunakan NCO Untuk Menghasilkan Sinyal Analog." },
  { "en": "Apa Itu Aliasing Dalam Grafika Komputer?", "id": "Tampilan Tepi Bergerigi (Jaggies) Akibat Sampling Rendah." },
  { "en": "Apa Itu Anti-Aliasing (Grafika)?", "id": "Teknik Untuk Menghaluskan Tepi Bergerigi." },
  { "en": "Apa Itu Sistem Interpolasi Orde Nol (Zero-Order Hold)?", "id": "Menahan Setiap Nilai Sampel Selama Satu Periode." },
  { "en": "Apa Itu Sistem Interpolasi Orde Pertama (First-Order Hold)?", "id": "Menghubungkan Nilai Sampel Dengan Garis Lurus." },
  { "en": "Apa Itu Transformasi-Z (Z-Transform)?", "id": "Alat Matematis Analisis Sinyal Waktu Diskret." },
  { "en": "Apa Fungsi Transformasi-Z?", "id": "Analog Dengan Transformasi Laplace Untuk Sinyal Diskret." },
  { "en": "Apa Itu Daerah Konvergensi (Region of Convergence)?", "id": "Daerah Di Bidang-Z Di Mana Z-Transform Konvergen." },
  { "en": "Apa Itu Metode FDTD (Finite-Difference Time-Domain)?", "id": "Metode Komputasi Penyelesai Masalah Elektromagnetik." },
  { "en": "Apa Itu Metode Elemen Hingga (FEM)?", "id": "Metode Numerik Penyelesai Persamaan Diferensial Parsial." },
  { "en": "Di Mana FEM (Finite Element Method) Digunakan?", "id": "Desain Antena, Analisis Termal, Analisis Stres." },
  { "en": "Apa Itu Metode Elemen Batas (BEM)?", "id": "Metode Numerik Lain Untuk Masalah Elektromagnetik." },
  { "en": "Apa Itu Induktansi Diri (Self-Inductance)?", "id": "Induksi Tegangan Akibat Perubahan Arus Kumparan Sendiri." },
  { "en": "Apa Itu Sambaran Petir Langsung (Direct Strike)?", "id": "Petir Menyambar Langsung Objek Di Permukaan Bumi." },
  { "en": "Apa Itu Sambaran Petir Tidak Langsung (Indirect Strike)?", "id": "Petir Menyambar Dekat Objek, Menginduksi Tegangan." },
  { "en": "Apa Itu Ikatan (Bonding) Dalam Sistem Grounding?", "id": "Menghubungkan Bagian Logam Menyamakan Potensial." },
  { "en": "Apa Itu Elektroda Tanah (Ground Rod)?", "id": "Batang Konduktif Yang Ditanam Ke Tanah." },
  { "en": "Apa Itu Resistivitas Tanah?", "id": "Ukuran Kemampuan Tanah Menghambat Arus Listrik." },
  { "en": "Apa Itu Inverter Sumber Arus (Current Source Inverter)?", "id": "Inverter Yang Diberi Input Sumber Arus DC." },
  { "en": "Apa Itu Inverter Sumber Tegangan (Voltage Source Inverter)?", "id": "Inverter Yang Diberi Input Sumber Tegangan DC." },
  { "en": "Apa Itu Inverter Enam Langkah (Six-Step Inverter)?", "id": "Jenis Inverter Tiga Fasa Sederhana." },
  { "en": "Apa Itu Inverter NPC (Neutral Point Clamped)?", "id": "Jenis Inverter Multilevel Yang Populer." },
  { "en": "Apa Itu Penyearah Active Front End (AFE)?", "id": "Penyearah Pengontrol Aliran Daya Dua Arah." },
  { "en": "Apa Itu Pengereman Regeneratif (Regenerative Braking)?", "id": "Mengubah Energi Kinetik Menjadi Listrik Saat Pengereman." },
  { "en": "Apa Itu Perajang DC (DC Chopper)?", "id": "Rangkaian Pengubah Tegangan DC Tetap." },
  { "en": "Apa Itu Perajang Jones (Jones Chopper)?", "id": "Jenis Rangkaian Perajang DC." },
  { "en": "Apa Itu Perajang Morgan (Morgan Chopper)?", "id": "Jenis Lain Rangkaian Perajang DC." },
  { "en": "Apa Itu Amplifier Kelas E?", "id": "Amplifier Switching Efisiensi Tinggi Untuk Frekuensi Radio." },
  { "en": "Apa Itu Amplifier Kelas F?", "id": "Amplifier Switching Yang Menggunakan Resonator Harmonik." },
  { "en": "Apa Itu Amplifier Doherty?", "id": "Teknik Amplifier Peningkat Efisiensi Daya Mundur." },
  { "en": "Apa Itu Linearisasi (Linearization)?", "id": "Teknik Untuk Mengurangi Distorsi Pada Power Amplifier." },
  { "en": "Apa Itu Predistorsi Digital?", "id": "Teknik Linearisasi Pengubah Sinyal Sebelum Amplifikasi." },
  { "en": "Apa Itu Efek Feroresonansi (Ferroresonance)?", "id": "Osilasi Non-Linear Berbahaya Dalam Jaringan Listrik." },
  { "en": "Apa Itu Galloping Konduktor?", "id": "Osilasi Frekuensi Rendah Amplitudo Besar Saluran Transmisi." },
  { "en": "Apa Itu Spacer Damper?", "id": "Perangkat Mekanis Pada Saluran Transmisi." },
  { "en": "Apa Itu Surge Impedance Loading (SIL)?", "id": "Beban Saat Saluran Transmisi Tidak Menghasilkan/Menyerap VAR." },
  { "en": "Apa Itu Pengubah Tap (Tap Changer)?", "id": "Mekanisme Pengubah Rasio Lilitan Transformator." },
  { "en": "Apa Itu On-Load Tap Changer (OLTC)?", "id": "Pengubah Tap Saat Trafo Berbeban." },
  { "en": "Apa Itu Relai Buchholz?", "id": "Relai Proteksi Transformator Berbasis Deteksi Gas." },
  { "en": "Apa Itu Uji Sirkuit Terbuka (OC) Transformator?", "id": "Menentukan Kerugian Inti Besi, Parameter Magnetisasi." },
  { "en": "Apa Itu Uji Sirkuit Pendek (SC) Transformator?", "id": "Menentukan Kerugian Tembaga, Parameter Lilitan." },
  { "en": "Apa Itu Uji Polaritas Transformator?", "id": "Menentukan Polaritas Relatif Terminal Lilitan." },
  { "en": "Apa Itu Penutup Balik Otomatis (Autorecloser)?", "id": "Pemutus Sirkuit Otomatis Pembuka, Penutup Kembali." },
  { "en": "Mengapa Penutup Balik Otomatis (Autorecloser) Digunakan?", "id": "Sebagian Besar Gangguan Jaringan Bersifat Sementara." },
  { "en": "Apa Itu Koordinasi Isolasi?", "id": "Mendesain Kekuatan Isolasi Sesuai Tegangan Lebih." },
  { "en": "Apa Itu Basic Insulation Level (BIL)?", "id": "Tingkat Isolasi Dasar Terhadap Tegangan Impuls Petir." },
  { "en": "Apa Itu Switching Insulation Level (SIL)?", "id": "Tingkat Isolasi Terhadap Tegangan Impuls Switching." },
  { "en": "Apa Itu Teorema Biseksi Bartlett?", "id": "Menyederhanakan Analisis Jaringan Listrik Simetris." },
  { "en": "Apa Langkah Pertama Dalam Teorema Superposisi?", "id": "Memilih Satu Sumber, Menonaktifkan Yang Lain." },
  { "en": "Bagaimana Menonaktifkan Sumber Tegangan Independen?", "id": "Menggantinya Dengan Hubung Singkat (Short Circuit)." },
  { "en": "Bagaimana Menonaktifkan Sumber Arus Independen?", "id": "Menggantinya Dengan Sirkuit Terbuka (Open Circuit)." },
  { "en": "Apa Itu Analisis Gangguan Simetris?", "id": "Analisis Gangguan Tiga Fasa Seimbang." },
  { "en": "Apa Itu Analisis Gangguan Asimetris?", "id": "Analisis Gangguan Satu Fasa Atau Dua Fasa." },
  { "en": "Apa Yang Digunakan Untuk Menganalisis Gangguan Asimetris?", "id": "Komponen Simetris (Urutan Positif, Negatif, Nol)." },
  { "en": "Apa Itu Persamaan Ayunan (Swing Equation)?", "id": "Mendeskripsikan Dinamika Rotor Generator Sinkron." },
  { "en": "Apa Itu Kriteria Luas Sama (Equal Area Criterion)?", "id": "Metode Grafis Analisis Stabilitas Transien Generator." },
  { "en": "Apa Kepanjangan AMI (Advanced Metering Infrastructure)?", "id": "Infrastruktur Pengukuran Tingkat Lanjut." },
  { "en": "Apa Kepanjangan PMU (Phasor Measurement Unit)?", "id": "Unit Pengukuran Fasor." },
  { "en": "Apa Fungsi PMU (Phasor Measurement Unit)?", "id": "Mengukur Fasor Tegangan, Arus Sinkron Waktu." },
  { "en": "Apa Itu Jalur Kritis (Critical Path) Desain Digital?", "id": "Jalur Penundaan Terpanjang Antara Dua Register." },
  { "en": "Apa Yang Ditentukan Oleh Jalur Kritis?", "id": "Frekuensi Clock Maksimum Yang Mungkin." },
  { "en": "Apa Itu Power Gating?", "id": "Teknik Mematikan Daya Ke Blok Logika Tidak Aktif." },
  { "en": "Apa Tujuan Dari Power Gating?", "id": "Mengurangi Konsumsi Daya Bocor (Leakage Power)." },
  { "en": "Apa Kepanjangan MESFET (Metal-Semiconductor Field-Effect Transistor)?", "id": "Transistor Efek Medan Logam-Semikonduktor." },
  { "en": "Apa Material Umum Untuk MESFET?", "id": "Galium Arsenida (GaAs)." },
  { "en": "Apa Kepanjangan HEMT (High-Electron-Mobility Transistor)?", "id": "Transistor Mobilitas Elektron Tinggi." },
  { "en": "Apa Keuntungan HEMT (High-Electron-Mobility Transistor)?", "id": "Kebisingan Sangat Rendah Pada Frekuensi Tinggi." },
  { "en": "Bagaimana Hubungan Return Loss Dan VSWR?", "id": "Keduanya Mengukur Tingkat Ketidaksesuaian Impedansi." },
  { "en": "Nilai Return Loss Yang Baik Adalah?", "id": "Angka Positif Yang Besar (Dalam dB)." },
  { "en": "Nilai VSWR (Voltage Standing Wave Ratio) Yang Baik Adalah?", "id": "Dekat Dengan Satu Banding Satu (1:1)." },
  { "en": "Apa Itu Faktor Kualitas (Q) Tidak Berbeban?", "id": "Ukuran Kehilangan Energi Internal Sebuah Resonator." },
  { "en": "Apa Itu Faktor Kualitas (Q) Berbeban?", "id": "Ukuran Kehilangan Energi Total Sebuah Resonator." },
  { "en": "Apa Itu VSA (Vector Signal Analyzer)?", "id": "Menganalisis Amplitudo, Fasa Sinyal Termodulasi." },
  { "en": "Apa Beda Spectrum Analyzer Dan VSA?", "id": "VSA Menganalisis Sinyal Domain Waktu, Frekuensi." },
  { "en": "Apa Itu Pemicu Tepi (Edge Triggering) Logic Analyzer?", "id": "Memicu Pengambilan Data Pada Tepi Naik/Turun." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gabungan Gaya Listrik, Magnet Pada Muatan Bergerak." },
  { "en": "Apa Itu Reluktansi Dalam Sirkuit Magnetik?", "id": "Analogi Hambatan Dalam Sirkuit Listrik." },
  { "en": "Apa Kepanjangan MMF (Magnetomotive Force)?", "id": "Gaya Gerak Magnet." },
  { "en": "Apa Satuan MMF (Magnetomotive Force)?", "id": "Ampere-Lilit (Ampere-Turns)." },
  { "en": "Apa Itu Aturan Tangan Kanan Medan Magnet?", "id": "Menentukan Arah Medan Magnet Di Sekitar Kawat." },
  { "en": "Apa Fungsi Aturan Analisis Root Locus?", "id": "Menentukan Jalur Kutub Sistem Loop Tertutup." },
  { "en": "Apa Itu Titik Breakaway/Break-in Pada Root Locus?", "id": "Titik Lokus Meninggalkan Atau Memasuki Sumbu Riil." },
  { "en": "Apa Itu Asimtot Pada Root Locus?", "id": "Jalur Yang Diikuti Lokus Menuju Tak Terhingga." },
  { "en": "Apa Itu Titik Uji (Test Point) Pada PCB?", "id": "Titik Akses Untuk Pengujian Dan Debugging." },
  { "en": "Apa Itu Tanda Fidusia (Fiducial Mark)?", "id": "Tanda Referensi Optik Mesin Perakitan Otomatis." },
  { "en": "Apa Itu Stensil Pasta Solder?", "id": "Lembaran Logam Tipis Berlubang Aplikasi Pasta." },
  { "en": "Apa Beda Efek Piezoelektrik Dan Piezoresistif?", "id": "Piezoelektrik Menghasilkan Tegangan, Piezoresistif Mengubah Hambatan." },
  { "en": "Di Mana Efek Piezoresistif Digunakan?", "id": "Sensor Tekanan Dan Strain Gauge Semikonduktor." },
  { "en": "Efek Mana Yang Dapat Dibalik (Reversible)?", "id": "Efek Seebeck Dan Peltier (Termoelektrik)." },
  { "en": "Apa Fungsi Dioda Varactor?", "id": "Sebagai Kapasitor Yang Dikendalikan Oleh Tegangan." },
  { "en": "Apa Fungsi Dioda PIN?", "id": "Sebagai Sakelar Atau Attenuator Frekuensi Radio." },
  { "en": "Apa Itu Pengikut Source (Common-Drain)?", "id": "Konfigurasi Amplifier MOSFET Penguatan Tegangan Hampir Satu." },
  { "en": "Apa Karakteristik Konfigurasi Common-Gate?", "id": "Impedansi Input Rendah, Impedansi Output Tinggi." },
  { "en": "Apa Itu Pasangan Diferensial (Differential Pair)?", "id": "Blok Bangunan Dasar Amplifier Operasional." },
  { "en": "Apa Itu Beban Aktif (Active Load)?", "id": "Menggunakan Transistor Sebagai Beban Penguatan Tinggi." },
  { "en": "Apa Itu Sumber Arus Widlar?", "id": "Sumber Arus Yang Dapat Menghasilkan Arus Kecil." },
  { "en": "Apa Itu Cermin Arus Wilson?", "id": "Cermin Arus Dengan Kinerja Lebih Baik." },
  { "en": "Apa Itu Referensi Celah Pita (Bandgap Reference)?", "id": "Sirkuit Penghasil Tegangan Referensi Stabil Suhu." },
  { "en": "Berapa Tegangan Celah Pita (Bandgap) Silikon?", "id": "Sekitar 1.22 Volt Pada Suhu Nol Mutlak." },
  { "en": "Apa Itu Konduksi Sub-Treshold?", "id": "Arus Bocor Kecil Saat MOSFET Seharusnya Mati." },
  { "en": "Apa Itu Drain-Induced Barrier Lowering (DIBL)?", "id": "Efek Kanal Pendek Penurun Tegangan Treshold." },
  { "en": "Apa Itu Efek Badan (Body Effect)?", "id": "Perubahan Tegangan Treshold Akibat Tegangan Substrat." },
  { "en": "Apa Itu Fenomena Latchup?", "id": "Hubung Singkat Parasitik Pada Struktur CMOS." },
  { "en": "Apa Itu Dioda Proteksi ESD (Electrostatic Discharge)?", "id": "Dioda Internal Pelindung Pin IC Dari ESD." },
  { "en": "Apa Itu Filter Elemen Terdistribusi?", "id": "Filter Yang Dibuat Dari Saluran Transmisi." },
  { "en": "Kapan Filter Elemen Terdistribusi Digunakan?", "id": "Pada Frekuensi Sangat Tinggi (Microwave)." },
  { "en": "Apa Itu Resonator Rongga (Cavity Resonator)?", "id": "Rongga Logam Tertutup Beresonansi Frekuensi Mikro." },
  { "en": "Apa Itu Resonator Heliks (Helical Resonator)?", "id": "Kumparan Dalam Pelindung Konduktif, Faktor Q Tinggi." },
  { "en": "Apa Itu Filter Kristal?", "id": "Filter Sangat Selektif Berbasis Resonator Kristal Kuarsa." },
  { "en": "Apa Itu Filter Kristal Monolitik?", "id": "Beberapa Resonator Kristal Dibuat Dalam Satu Wafer." },
  { "en": "Apa Itu Filter Mekanis?", "id": "Filter Yang Menggunakan Resonansi Mekanis." },
  { "en": "Apa Itu Filter Desimasi?", "id": "Filter Low-pass Digital Yang Digunakan Sebelum Desimasi." },
  { "en": "Apa Itu Filter Interpolasi?", "id": "Filter Low-pass Digital Yang Digunakan Setelah Interpolasi." },
  { "en": "Apa Itu Filter CIC (Cascaded Integrator-Comb)?", "id": "Filter Digital Efisien Perubahan Laju Sampling." },
  { "en": "Apa Itu Filter Rata-Rata Bergerak (Moving Average)?", "id": "Filter FIR Sederhana Merata-ratakan Sampel Input." },
  { "en": "Apa Itu Jendela (Window) Kaiser?", "id": "Jendela Fleksibel Dengan Parameter Kontrol Trade-off." },
  { "en": "Apa Itu Transformator Hilbert?", "id": "Filter All-pass Penggeser Fasa Sinyal 90 Derajat." },
  { "en": "Apa Itu Sinyal Analitik?", "id": "Sinyal Bernilai Kompleks Tanpa Frekuensi Negatif." },
  { "en": "Apa Itu Demodulasi I/Q?", "id": "Menggunakan Sinyal In-phase, Quadrature Untuk Demodulasi." },
  { "en": "Apa Itu Ortogonalitas?", "id": "Sifat Dua Sinyal Tidak Saling Mengganggu." },
  { "en": "Apa Itu Ortogonalitas Kode Dalam CDMA?", "id": "Setiap Pengguna Diberi Kode Unik Ortogonal." },
  { "en": "Apa Itu Kode Walsh?", "id": "Jenis Kode Ortogonal Digunakan Dalam CDMA." },
  { "en": "Apa Itu Kode Gold?", "id": "Urutan Biner Semu-Acak Sifat Korelasi Baik." },
  { "en": "Apa Itu Penerima Rake?", "id": "Penerima Radio Untuk Melawan Efek Multipath Fading." },
  { "en": "Apa Itu Multipath Fading?", "id": "Fluktuasi Sinyal Akibat Pantulan Berganda." },
  { "en": "Apa Itu Pergeseran Doppler (Doppler Shift)?", "id": "Perubahan Frekuensi Akibat Gerakan Relatif Sumber/Penerima." },
  { "en": "Apa Itu Anggaran Taut (Link Budget)?", "id": "Perhitungan Semua Penguatan, Kerugian Sistem Komunikasi." },
  { "en": "Apa Itu Effective Isotropic Radiated Power (EIRP)?", "id": "Daya Efektif Yang Dipancarkan Dari Antena." },
  { "en": "Apa Itu G/T (Gain-to-Noise-Temperature)?", "id": "Ukuran Kinerja Stasiun Penerima Satelit." },
  { "en": "Apa Itu Uji Dua Nada (Two-Tone Test)?", "id": "Menguji Linearitas Amplifier Menggunakan Dua Sinyal Sinus." },
  { "en": "Apa Itu Lantai Derau (Noise Floor)?", "id": "Level Dasar Derau Sistem Pengukuran." },
  { "en": "Apa Itu Rentang Dinamis (Dynamic Range)?", "id": "Rentang Antara Sinyal Terkuat Dan Terlemah." },
  { "en": "Apa Itu Titik Intersep (IP3, IP2)?", "id": "Ukuran Teoritis Linearitas Komponen Frekuensi Radio." },
  { "en": "Apa Itu Titik Kompresi 1-dB?", "id": "Titik Di Mana Penguatan Amplifier Turun 1 dB." },
  { "en": "Apa Itu Rangkaian Pembiasan (Biasing Circuit)?", "id": "Rangkaian Penyedia Titik Operasi DC Transistor." },
  { "en": "Apa Itu Pemutusan Termal (Thermal Shutdown)?", "id": "Fitur Proteksi Mematikan IC Saat Terlalu Panas." },
  { "en": "Apa Itu Under-Voltage Lockout (UVLO)?", "id": "Mematikan Sirkuit Saat Tegangan Catu Daya Rendah." },
  { "en": "Apa Itu Histeresis Pada Komparator?", "id": "Perbedaan Antara Tegangan Treshold Naik Dan Turun." },
  { "en": "Apa Tujuan Histeresis Pada Komparator?", "id": "Mencegah Osilasi Akibat Input Berderau." },
  { "en": "Apa Itu Komparator Jendela (Window Comparator)?", "id": "Mendeteksi Tegangan Input Dalam Rentang Tertentu." },
  { "en": "Apa Itu Penyearah Presisi (Precision Rectifier)?", "id": "Rangkaian Penyearah Menggunakan Op-Amp Akurasi Tinggi." },
  { "en": "Apa Keuntungan Penyearah Presisi?", "id": "Dapat Menyearahkan Sinyal Dengan Amplitudo Kecil." },
  { "en": "Apa Itu Detektor Puncak (Peak Detector)?", "id": "Rangkaian Penyimpan Nilai Tegangan Puncak." },
  { "en": "Apa Itu Amplifier Log/Antilog?", "id": "Amplifier Output Logaritmik/Anti-logaritmik Terhadap Input." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Pipeline?", "id": "Arsitektur ADC Kecepatan Tinggi." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter) Flash?", "id": "Arsitektur ADC Paling Cepat Menggunakan Banyak Komparator." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter) String?", "id": "Arsitektur DAC Sederhana Menggunakan Jaringan Pembagi Tegangan." },
  { "en": "Apa Kepanjangan Dari HVDC (High-Voltage DC)?", "id": "Transmisi Listrik DC (Direct Current) Tegangan Tinggi." },
  { "en": "Apa Keuntungan Transmisi HVDC (High-Voltage DC)?", "id": "Kerugian Lebih Rendah Untuk Jarak Sangat Jauh." },
  { "en": "Apa Kepanjangan TCSC (Thyristor Controlled Series Capacitor)?", "id": "Kapasitor Seri Terkendali Thyristor." },
  { "en": "Apa Kepanjangan UPFC (Unified Power Flow Controller)?", "id": "Pengontrol Aliran Daya Terpadu." },
  { "en": "Apa Itu Inersia Jaringan (Grid Inertia)?", "id": "Kemampuan Jaringan Menahan Perubahan Frekuensi." },
  { "en": "Apa Sumber Utama Inersia Jaringan?", "id": "Massa Berputar Dari Generator Sinkron." },
  { "en": "Apa Itu Harmonik Dalam Sistem Tenaga?", "id": "Tegangan Atau Arus Kelipatan Frekuensi Dasar." },
  { "en": "Apa Itu Barel Shifter (Barrel Shifter)?", "id": "Sirkuit Digital Penggeser Bit Jumlah Variabel." },
  { "en": "Apa Itu Content-Addressable Memory (CAM)?", "id": "Memori Yang Mencari Berdasarkan Isinya." },
  { "en": "Apa Itu Clock Domain Crossing (CDC)?", "id": "Sinyal Yang Berpindah Antara Domain Clock Berbeda." },
  { "en": "Apa Masalah Utama Clock Domain Crossing (CDC)?", "id": "Berisiko Menyebabkan Metastabilitas." },
  { "en": "Apa Itu MOSFET Mode Deplesi?", "id": "Transistor Yang ON Saat Tegangan Gerbang Nol." },
  { "en": "Apa Itu MOSFET Mode Peningkatan (Enhancement)?", "id": "Transistor Yang OFF Saat Tegangan Gerbang Nol." },
  { "en": "Mana Jenis MOSFET Yang Paling Umum?", "id": "Mode Peningkatan (Enhancement Mode)." },
  { "en": "Apa Itu Sumur Kuantum (Quantum Well)?", "id": "Struktur Semikonduktor Pembatas Gerakan Partikel." },
  { "en": "Apa Itu Heterojunction?", "id": "Antarmuka Antara Dua Material Semikonduktor Berbeda." },
  { "en": "Apa Hubungan Noise Figure Dan Noise Temperature?", "id": "Keduanya Merupakan Ukuran Derau Dalam Sistem." },
  { "en": "Bagaimana Menghitung Noise Figure Bertingkat (Cascaded)?", "id": "Menggunakan Rumus Friis Untuk Noise Figure." },
  { "en": "Apa Kepanjangan Kalibrasi VNA SOLT?", "id": "Short, Open, Load, Thru." },
  { "en": "Apa Kepanjangan Kalibrasi VNA TRL?", "id": "Thru, Reflect, Line." },
  { "en": "Apa Itu Metode Tuning PID Cohen-Coon?", "id": "Metode Tuning Alternatif Ziegler-Nichols." },
  { "en": "Apa Itu Internal Model Control (IMC)?", "id": "Strategi Desain Kontroler Berbasis Model Proses." },
  { "en": "Apa Itu Kerugian Dielektrik (Dielectric Loss)?", "id": "Disipasi Energi Panas Dalam Material Dielektrik." },
  { "en": "Apa Itu Loss Tangent (Tan δ)?", "id": "Ukuran Kerugian Energi Dalam Material Dielektrik." },
  { "en": "Apa Beda Amplifier VFA (Voltage Feedback) Dan CFA?", "id": "VFA Dibatasi Gain-Bandwidth, CFA Tidak." },
  { "en": "Apa Itu Rangkaian Kapasitor Bertukar (Switched Capacitor)?", "id": "Mensimulasikan Resistor Menggunakan Kapasitor Dan Sakelar." },
  { "en": "Apa Itu Transformator PCB Tanpa Inti (Coreless)?", "id": "Lilitan Dicetak Langsung Pada PCB Tanpa Inti." },
  { "en": "Apa Kepanjangan DAQ (Data Acquisition)?", "id": "Akuisisi Data." },
  { "en": "Apa Saja Komponen Sistem DAQ (Data Acquisition)?", "id": "Sensor, Pengkondisi Sinyal, ADC, Komputer." },
  { "en": "Apa Arti Akurasi DMM (Digital Multimeter) Dalam Digit?", "id": "Contoh: 3 ½ Digit Menampilkan Hingga 1999." },
  { "en": "Apa Itu Standar Keamanan IEC 62368?", "id": "Standar Keselamatan Berbasis Bahaya Peralatan Elektronik." },
  { "en": "Apa Itu Isolasi Ganda (Double Insulation)?", "id": "Peralatan Dengan Isolasi Dasar Dan Tambahan." },
  { "en": "Apa Simbol Untuk Isolasi Ganda?", "id": "Dua Kotak Konsentris." },
  { "en": "Apa Beda Ground FE (Functional Earth) Dan PE?", "id": "PE Untuk Keselamatan, FE Untuk Fungsi Sirkuit." },
  { "en": "Apa Itu Konektor TRS (Tip-Ring-Sleeve)?", "id": "Konektor Audio Tiga Kontak (Stereo/Seimbang)." },
  { "en": "Mana Yang Lebih Baik, XLR Atau TRS Seimbang?", "id": "Keduanya Sama Baiknya Untuk Menolak Derau." },
  { "en": "Apa Itu Arus Konduksi?", "id": "Aliran Pembawa Muatan Dalam Sebuah Konduktor." },
  { "en": "Apa Itu Elektrolit?", "id": "Zat Yang Menghantarkan Listrik Melalui Ion." },
  { "en": "Apa Itu Anion Dan Kation?", "id": "Anion Adalah Ion Negatif, Kation Ion Positif." },
  { "en": "Apa Itu Pasivasi Dalam Elektronika?", "id": "Pembentukan Lapisan Pelindung Pada Permukaan Semikonduktor." },
  { "en": "Apa Itu Galium Arsenida (GaAs)?", "id": "Material Semikonduktor Untuk Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Indium Fosfida (InP)?", "id": "Semikonduktor Kecepatan Tinggi Aplikasi Optoelektronik." },
  { "en": "Apa Itu Silikon Germanium (SiGe)?", "id": "Paduan Peningkat Kinerja Transistor Berbasis Silikon." },
  { "en": "Apa Itu Epitaksi?", "id": "Proses Pertumbuhan Lapisan Kristal Tipis Di Atas Substrat." },
  { "en": "Apa Itu Molecular Beam Epitaxy (MBE)?", "id": "Teknik Epitaksi Presisi Tinggi Dalam Vakum." },
  { "en": "Apa Itu Metalorganic Chemical Vapour Deposition (MOCVD)?", "id": "Teknik Deposisi Untuk Pertumbuhan Lapisan Tipis." },
  { "en": "Apa Itu Doping Retrograde?", "id": "Profil Doping Puncak Di Bawah Permukaan." },
  { "en": "Apa Itu Implantasi Channel-stop?", "id": "Implantasi Ion Pencegah Kebocoran Antar Transistor." },
  { "en": "Apa Itu Lightly Doped Drain (LDD)?", "id": "Struktur Transistor Pengurang Efek Hot-Carrier." },
  { "en": "Apa Itu Salicide (Self-Aligned Silicide)?", "id": "Proses Pembentukan Silisida Pengurang Resistansi Kontak." },
  { "en": "Apa Itu Interkoneksi (Interconnect)?", "id": "Jalur Logam Penghubung Komponen Dalam IC." },
  { "en": "Bahan Apa Untuk Interkoneksi?", "id": "Aluminium (Al) Atau Tembaga (Cu)." },
  { "en": "Apa Itu Chemical-Mechanical Planarization (CMP)?", "id": "Proses Perataan Permukaan Wafer Secara Kimia-Mekanis." },
  { "en": "Apa Itu Yield Manufaktur Semikonduktor?", "id": "Persentase Die Fungsional Per Wafer." },
  { "en": "Apa Itu Binning Komponen?", "id": "Proses Sortir Komponen Berdasarkan Kinerja." },
  { "en": "Apa Itu Nomor Lot Dan Wafer?", "id": "Kode Identifikasi Pelacakan Proses Manufaktur." },
  { "en": "Apa Itu Ruang Bersih (Cleanroom)?", "id": "Lingkungan Terkontrol Dengan Kontaminasi Partikel Rendah." },
  { "en": "Bagaimana Klasifikasi Ruang Bersih?", "id": "Berdasarkan Jumlah Partikel Per Satuan Volume." },
  { "en": "Apa Itu Mask (Photomask) Litografi?", "id": "Pelat Kaca Dengan Pola Sirkuit." },
  { "en": "Apa Itu Stepper Litografi?", "id": "Mesin Pemproyeksi Pola Mask Ke Wafer." },
  { "en": "Apa Itu Photoresist?", "id": "Material Peka Cahaya Dalam Proses Litografi." },
  { "en": "Apa Beda Photoresist Positif Dan Negatif?", "id": "Positif Larut, Negatif Mengeras Saat Terkena Cahaya." },
  { "en": "Apa Itu Optical Proximity Correction (OPC)?", "id": "Modifikasi Pola Mask Mengkompensasi Efek Difraksi." },
  { "en": "Apa Itu Phase-Shift Mask (PSM)?", "id": "Mask Canggih Pemanfaat Interferensi Resolusi Tinggi." },
  { "en": "Apa Itu Extreme Ultraviolet Lithography (EUVL)?", "id": "Litografi Generasi Berikutnya Menggunakan Cahaya EUV." },
  { "en": "Apa Itu Bus Sinkron?", "id": "Transfer Data Disinkronkan Oleh Sinyal Clock Bersama." },
  { "en": "Apa Itu Bus Asinkron?", "id": "Transfer Data Menggunakan Sinyal Jabat Tangan." },
  { "en": "Sebutkan Sinyal Jabat Tangan Umum?", "id": "Request (REQ) Dan Acknowledge (ACK)." },
  { "en": "Apa Itu Arbitrase Bus?", "id": "Proses Menentukan Master Bus Mana Mendapat Akses." },
  { "en": "Apa Itu Arbitrase Daisy Chain?", "id": "Skema Prioritas Sederhana Berdasarkan Posisi Fisik." },
  { "en": "Apa Itu Transfer Mode Burst?", "id": "Mentransfer Blok Data Dalam Satu Sesi Akses Bus." },
  { "en": "Apa Itu Koherensi Cache?", "id": "Memastikan Semua Salinan Data Di Cache Konsisten." },
  { "en": "Apa Itu Protokol MESI?", "id": "Protokol Koherensi Cache (Modified, Exclusive, Shared, Invalid)." },
  { "en": "Apa Itu Cache Tulis Langsung (Write-Through)?", "id": "Menulis Ke Cache Dan Memori Utama Bersamaan." },
  { "en": "Apa Itu Cache Tulis Balik (Write-Back)?", "id": "Menulis Ke Cache, Memperbarui Memori Nanti." },
  { "en": "Mana Yang Lebih Cepat, Write-Through Atau Write-Back?", "id": "Cache Tulis Balik (Write-Back)." },
  { "en": "Apa Itu Instruction Pointer (Program Counter)?", "id": "Register CPU Penunjuk Alamat Instruksi Berikutnya." },
  { "en": "Apa Itu Stack Pointer?", "id": "Register CPU Penunjuk Ke Puncak Stack." },
  { "en": "Apa Itu Stack?", "id": "Area Memori Data Sementara (LIFO)." },
  { "en": "Apa Kepanjangan LIFO (Last-In, First-Out)?", "id": "Terakhir Masuk, Pertama Keluar." },
  { "en": "Apa Itu Tabel Vektor Interupsi?", "id": "Tabel Alamat Penunjuk Rutin Penanganan Interupsi." },
  { "en": "Apa Itu Non-Maskable Interrupt (NMI)?", "id": "Interupsi Prioritas Tertinggi Tidak Dapat Diabaikan." },
  { "en": "Apa Itu Polling?", "id": "Proses CPU Berulang Kali Memeriksa Status Perangkat." },
  { "en": "Apa Fungsi Watchdog Timer?", "id": "Mencegah Sistem Terjebak Dalam Loop Tak Terhingga." },
  { "en": "Apa Itu Plot Nyquist?", "id": "Plot Respon Frekuensi Dalam Bidang Kompleks." },
  { "en": "Apa Itu Kriteria Stabilitas Routh-Hurwitz?", "id": "Metode Matematis Menentukan Stabilitas Tanpa Mencari Akar." },
  { "en": "Apa Itu Keteramatan (Observability)?", "id": "Kemampuan Menentukan Keadaan Sistem Dari Output." },
  { "en": "Apa Itu Keterkontrolan (Controllability)?", "id": "Kemampuan Menggerakkan Sistem Ke Keadaan Apapun." },
  { "en": "Apa Itu Model Reference Adaptive Control (MRAC)?", "id": "Sistem Kontrol Adaptif Menggunakan Model Referensi." },
  { "en": "Apa Itu Kontrol Logika Fuzzy?", "id": "Sistem Kontrol Berdasarkan Logika Derajat Kebenaran." },
  { "en": "Apa Itu Jaringan Saraf Tiruan (JST)?", "id": "Model Komputasi Terinspirasi Jaringan Saraf Biologis." },
  { "en": "Apa Itu Algoritma Genetika?", "id": "Algoritma Optimisasi Terinspirasi Evolusi Biologis." },
  { "en": "Apa Itu Transorb?", "id": "Nama Merek Umum Untuk Dioda TVS." },
  { "en": "Apa Itu Tembus Zener?", "id": "Mekanisme Tembus Pada Dioda Doping Tinggi." },
  { "en": "Apa Itu Tembus Longsoran (Avalanche)?", "id": "Mekanisme Tembus Akibat Multiplikasi Longsoran." },
  { "en": "Apa Itu Cincin Korona (Corona Ring)?", "id": "Cincin Logam Pendistribusi Gradien Medan Listrik." },
  { "en": "Di Mana Cincin Korona Digunakan?", "id": "Isolator Tegangan Sangat Tinggi." },
  { "en": "Apa Itu Cincin Grading?", "id": "Nama Lain Untuk Cincin Korona." },
  { "en": "Apa Itu Jarak Rambat Isolator?", "id": "Jarak Minimum Permukaan Isolator Mencegah Flashover." },
  { "en": "Apa Itu Hidrofobisitas Isolator?", "id": "Kemampuan Permukaan Isolator Menolak Air." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
