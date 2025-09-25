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


  { "en": "Apa Itu Logika Digital?", "id": "Sistem Yang Beroperasi Pada Nilai Diskrit." },
  { "en": "Apa Dua Nilai Logika Dasar?", "id": "Benar (1) Dan Salah (0)." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Blok Bangunan Dasar Sirkuit Digital." },
  { "en": "Sebutkan Tiga Gerbang Logika Dasar?", "id": "AND, OR, Dan NOT." },
  { "en": "Apa Fungsi Gerbang AND?", "id": "Output 1 Jika Semua Input 1." },
  { "en": "Apa Fungsi Gerbang OR?", "id": "Output 1 Jika Salah Satu Input 1." },
  { "en": "Apa Fungsi Gerbang NOT?", "id": "Membalikkan Nilai Input Logika." },
  { "en": "Apa Nama Lain Gerbang NOT?", "id": "Inverter." },
  { "en": "Apa Itu Tabel Kebenaran?", "id": "Menunjukkan Output Untuk Semua Kombinasi Input." },
  { "en": "Apa Itu Aljabar Boolean?", "id": "Matematika Untuk Menganalisis Sirkuit Logika." },
  { "en": "Siapa Yang Mengembangkan Aljabar Boolean?", "id": "George Boole." },
  { "en": "Apa Simbol Untuk Operasi AND?", "id": "Titik (·) Atau Tanpa Simbol." },
  { "en": "Apa Simbol Untuk Operasi OR?", "id": "Tanda Tambah (+)." },
  { "en": "Apa Simbol Untuk Operasi NOT?", "id": "Garis Di Atas (Bar) Atau Apostrof (')." },
  { "en": "Apa Itu Gerbang NAND?", "id": "Gerbang AND Diikuti Oleh Inverter." },
  { "en": "Apa Itu Gerbang NOR?", "id": "Gerbang OR Diikuti Oleh Inverter." },
  { "en": "Apa Itu Gerbang XOR (Exclusive OR)?", "id": "Output 1 Jika Input Tidak Sama." },
  { "en": "Apa Itu Gerbang XNOR (Exclusive NOR)?", "id": "Output 1 Jika Input Sama." },
  { "en": "Apa Itu Gerbang Universal?", "id": "Gerbang Yang Dapat Membentuk Semua Fungsi." },
  { "en": "Gerbang Mana Yang Dianggap Universal?", "id": "Gerbang NAND Dan NOR." },
  { "en": "Apa Itu Hukum De Morgan?", "id": "Aturan Untuk Menyederhanakan Ekspresi Boolean." },
  { "en": "Apa Hukum De Morgan Pertama?", "id": "Bukan (A DAN B) Adalah (Bukan A) ATAU (Bukan B)." },
  { "en": "Apa Hukum De Morgan Kedua?", "id": "Bukan (A ATAU B) Adalah (Bukan A) DAN (Bukan B)." },
  { "en": "Apa Itu Sirkuit Kombinasional?", "id": "Output Hanya Bergantung Pada Input Saat Ini." },
  { "en": "Apa Itu Sirkuit Sekuensial?", "id": "Output Bergantung Pada Input Dan Keadaan." },
  { "en": "Apa Itu Keadaan (State)?", "id": "Informasi Yang Disimpan Dalam Sirkuit." },
  { "en": "Apa Itu Elemen Memori?", "id": "Sirkuit Yang Dapat Menyimpan Bit." },
  { "en": "Apa Itu Flip-Flop?", "id": "Elemen Memori Bistabil Sinkron." },
  { "en": "Apa Itu Latch?", "id": "Elemen Memori Bistabil Asinkron." },
  { "en": "Apa Perbedaan Latch Dan Flip-Flop?", "id": "Flip-Flop Dipicu Tepi, Latch Dipicu Level." },
  { "en": "Apa Itu Sinyal Clock?", "id": "Sinyal Periodik Untuk Sinkronisasi." },
  { "en": "Apa Itu Tepi Naik (Rising Edge)?", "id": "Transisi Clock Dari 0 Ke 1." },
  { "en": "Apa Itu Tepi Turun (Falling Edge)?", "id": "Transisi Clock Dari 1 Ke 0." },
  { "en": "Apa Itu Flip-Flop SR?", "id": "Set-Reset Flip-Flop." },
  { "en": "Apa Kondisi Terlarang Flip-Flop SR?", "id": "Saat S Dan R Keduanya 1." },
  { "en": "Apa Itu Flip-Flop D?", "id": "Data Atau Delay Flip-Flop." },
  { "en": "Apa Fungsi Flip-Flop D?", "id": "Menyimpan Nilai Input D Saat Clock." },
  { "en": "Apa Itu Flip-Flop JK?", "id": "Flip-Flop Universal Tanpa Kondisi Terlarang." },
  { "en": "Apa Yang Terjadi Jika J Dan K Keduanya 1?", "id": "Output Akan Berubah Keadaan (Toggle)." },
  { "en": "Apa Itu Flip-Flop T?", "id": "Toggle Flip-Flop." },
  { "en": "Apa Fungsi Flip-Flop T?", "id": "Berubah Keadaan Saat T Adalah 1." },
  { "en": "Apa Itu Register?", "id": "Sekelompok Flip-Flop Untuk Menyimpan Data." },
  { "en": "Apa Itu Register Geser (Shift Register)?", "id": "Menggeser Data Bit Demi Bit." },
  { "en": "Apa Itu Penghitung (Counter)?", "id": "Sirkuit Yang Menghitung Urutan Angka." },
  { "en": "Apa Itu Penghitung Asinkron?", "id": "Flip-Flop Digerakkan Secara Berantai." },
  { "en": "Apa Nama Lain Penghitung Asinkron?", "id": "Ripple Counter." },
  { "en": "Apa Itu Penghitung Sinkron?", "id": "Semua Flip-Flop Digerakkan Oleh Clock Sama." },
  { "en": "Apa Itu Multiplexer (MUX)?", "id": "Memilih Satu Dari Banyak Sinyal Input." },
  { "en": "Apa Itu Demultiplexer (DEMUX)?", "id": "Mengirim Input Ke Salah Satu Output." },
  { "en": "Apa Fungsi Sinyal Select Pada MUX?", "id": "Untuk Memilih Jalur Input Mana." },
  { "en": "Apa Itu Decoder?", "id": "Mengaktifkan Satu Output Berdasarkan Kode Input." },
  { "en": "Apa Itu Encoder?", "id": "Menghasilkan Kode Biner Untuk Input Aktif." },
  { "en": "Apa Itu Encoder Prioritas?", "id": "Encoder Yang Mengatasi Beberapa Input Aktif." },
  { "en": "Apa Itu Peta Karnaugh (K-Map)?", "id": "Metode Grafis Untuk Penyederhanaan Boolean." },
  { "en": "Apa Itu Minterm?", "id": "Produk Logis Yang Mencakup Semua Variabel." },
  { "en": "Apa Itu Maxterm?", "id": "Jumlah Logis Yang Mencakup Semua Variabel." },
  { "en": "Apa Itu Sum of Products (SOP)?", "id": "Ekspresi OR Dari Term AND." },
  { "en": "Apa Itu Product of Sums (POS)?", "id": "Ekspresi AND Dari Term OR." },
  { "en": "Apa Itu Half Adder?", "id": "Menjumlahkan Dua Bit." },
  { "en": "Apa Output Dari Half Adder?", "id": "Sum Dan Carry." },
  { "en": "Apa Itu Full Adder?", "id": "Menjumlahkan Tiga Bit." },
  { "en": "Apa Input Dari Full Adder?", "id": "A, B, Dan Carry-In." },
  { "en": "Apa Itu Ripple-Carry Adder?", "id": "Penjumlah Multi-bit Berbasis Full Adder." },
  { "en": "Apa Itu Komparator?", "id": "Sirkuit Yang Membandingkan Dua Bilangan Biner." },
  { "en": "Apa Tiga Output Komparator?", "id": "Kurang Dari, Sama Dengan, Lebih Besar Dari." },
  { "en": "Apa Itu Mesin Keadaan (State Machine)?", "id": "Model Perilaku Sirkuit Sekuensial." },
  { "en": "Apa Itu Diagram Keadaan?", "id": "Representasi Grafis Dari Mesin Keadaan." },
  { "en": "Apa Itu Tabel Keadaan?", "id": "Representasi Tabular Dari Mesin Keadaan." },
  { "en": "Apa Itu Mesin Moore?", "id": "Output Hanya Bergantung Pada Keadaan Saat Ini." },
  { "en": "Apa Itu Mesin Mealy?", "id": "Output Bergantung Pada Keadaan Dan Input." },
  { "en": "Apa Itu Logika Programmable?", "id": "Sirkuit Yang Fungsinya Dapat Diprogram." },
  { "en": "Apa Itu Read-Only Memory (ROM)?", "id": "Dapat Dianggap Perangkat Logika Kombinasional." },
  { "en": "Apa Itu Programmable Logic Array (PLA)?", "id": "Bidang AND Dan OR Dapat Diprogram." },
  { "en": "Apa Itu Programmable Array Logic (PAL)?", "id": "Bidang AND Diprogram, Bidang OR Tetap." },
  { "en": "Apa Itu Complex Programmable Logic Device (CPLD)?", "id": "Perangkat Logika Yang Lebih Kompleks." },
  { "en": "Apa Itu Field-Programmable Gate Array (FPGA)?", "id": "Array Blok Logika Yang Dapat Diprogram." },
  { "en": "Apa Itu Look-Up Table (LUT)?", "id": "Blok Logika Dasar Dalam FPGA." },
  { "en": "Apa Itu Tipe Logika Positif?", "id": "Tegangan Tinggi Mewakili Logika 1." },
  { "en": "Apa Itu Tipe Logika Negatif?", "id": "Tegangan Rendah Mewakili Logika 1." },
  { "en": "Apa Itu Keluarga Logika?", "id": "Grup Sirkuit Terpadu Dengan Teknologi Sama." },
  { "en": "Apa Itu Transistor-Transistor Logic (TTL)?", "id": "Keluarga Logika Berbasis Transistor Bipolar." },
  { "en": "Apa Itu Complementary Metal-Oxide-Semiconductor (CMOS)?", "id": "Keluarga Logika Berbasis Transistor MOSFET." },
  { "en": "Apa Keuntungan Utama CMOS?", "id": "Konsumsi Daya Statis Sangat Rendah." },
  { "en": "Apa Itu Fan-Out?", "id": "Jumlah Maksimum Input Yang Dapat Digerakkan." },
  { "en": "Apa Itu Keterlambatan Propagasi (Propagation Delay)?", "id": "Waktu Perubahan Input Hingga Output." },
  { "en": "Apa Itu Margin Derau (Noise Margin)?", "id": "Kemampuan Sirkuit Menahan Derau." },
  { "en": "Apa Itu Glitch?", "id": "Pulsa Sesaat Yang Tidak Diinginkan." },
  { "en": "Apa Itu Bahaya (Hazard) Dalam Logika?", "id": "Penyebab Potensial Terjadinya Glitch." },
  { "en": "Apa Itu Bahaya Statis?", "id": "Output Berubah Sesaat Saat Seharusnya Tetap." },
  { "en": "Apa Itu Bahaya Dinamis?", "id": "Menyebabkan Transisi Output Yang Tidak Mulus." },
  { "en": "Apa Itu Logika Tiga Keadaan (Tri-State)?", "id": "Logika Dengan Keadaan Impedansi Tinggi." },
  { "en": "Apa Itu Keadaan Impedansi Tinggi (High-Z)?", "id": "Output Secara Efektif Terputus." },
  { "en": "Kapan Logika Tri-State Digunakan?", "id": "Untuk Memungkinkan Banyak Perangkat Berbagi Bus." },
  { "en": "Apa Itu Bus?", "id": "Sekelompok Kawat Yang Dibagi." },
  { "en": "Apa Itu Sistem Bilangan Biner?", "id": "Sistem Bilangan Berbasis Dua." },
  { "en": "Apa Itu Sistem Bilangan Heksadesimal?", "id": "Sistem Bilangan Berbasis Enam Belas." },
  { "en": "Apa Itu Kode Gray?", "id": "Kode Dimana Dua Nilai Berurutan." },
  { "en": "Apa Itu Binary Coded Decimal (BCD)?", "id": "Setiap Digit Desimal Dikodekan Biner." },
  { "en": "Apa Itu Paritas?", "id": "Metode Sederhana Untuk Deteksi Kesalahan." },
  { "en": "Apa Itu Bit Paritas?", "id": "Bit Tambahan Untuk Membuat Jumlah Ganjil/Genap." },
  { "en": "Apa Itu Checksum?", "id": "Nilai Untuk Mendeteksi Kesalahan Dalam Data." },
  { "en": "Apa Itu Cyclic Redundancy Check (CRC)?", "id": "Kode Deteksi Kesalahan Yang Lebih Kuat." },
  { "en": "Apa Itu Dua Komplemen?", "id": "Cara Merepresentasikan Bilangan Negatif." },
  { "en": "Bagaimana Cara Mencari Dua Komplemen?", "id": "Balikkan Semua Bit Dan Tambahkan Satu." },
  { "en": "Apa Itu Overflow Aritmetika?", "id": "Hasil Perhitungan Melebihi Kapasitas." },
  { "en": "Apa Itu Carry Look-Ahead Adder?", "id": "Penjumlah Berkecepatan Tinggi Dengan Logika Prediksi." },
  { "en": "Apa Itu Penjumlahan BCD?", "id": "Penjumlahan Angka Dalam Format BCD." },
  { "en": "Apa Itu Desain Logika Sinkron?", "id": "Operasi Disinkronkan Oleh Sinyal Clock." },
  { "en": "Apa Itu Desain Logika Asinkron?", "id": "Operasi Digerakkan Oleh Perubahan Sinyal." },
  { "en": "Apa Itu Metastabilitas?", "id": "Keadaan Tidak Stabil Dalam Flip-Flop." },
  { "en": "Apa Penyebab Metastabilitas?", "id": "Pelanggaran Waktu Setup Atau Hold." },
  { "en": "Apa Itu Waktu Setup?", "id": "Waktu Data Stabil Sebelum Clock." },
  { "en": "Apa Itu Waktu Hold?", "id": "Waktu Data Stabil Setelah Clock." },
  { "en": "Bagaimana Cara Mengurangi Metastabilitas?", "id": "Menggunakan Sirkuit Sinkronisasi." },
  { "en": "Apa Itu Sinkronisasi Dua Flip-Flop?", "id": "Metode Umum Untuk Sinkronisasi." },
  { "en": "Apa Itu Clock Skew?", "id": "Perbedaan Waktu Tiba Clock Di Titik Berbeda." },
  { "en": "Apa Itu Clock Jitter?", "id": "Variasi Periodik Dari Tepi Clock." },
  { "en": "Apa Itu Rangkaian Logika Saklar?", "id": "Menggunakan Saklar Untuk Mengimplementasikan Logika." },
  { "en": "Apa Itu Logika Pass-Transistor?", "id": "Menggunakan Transistor Sebagai Saklar." },
  { "en": "Apa Itu Transmission Gate?", "id": "Saklar Elektronik Dua Arah." },
  { "en": "Apa Komponen Transmission Gate?", "id": "Satu NMOS Dan Satu PMOS Paralel." },
  { "en": "Apa Itu Pull-Up Resistor?", "id": "Menarik Sinyal Ke Tegangan Tinggi." },
  { "en": "Apa Itu Pull-Down Resistor?", "id": "Menarik Sinyal Ke Tegangan Rendah." },
  { "en": "Apa Itu Open-Drain Output?", "id": "Output Yang Hanya Dapat Menarik Ke Rendah." },
  { "en": "Apa Itu Open-Collector Output?", "id": "Implementasi Open-Drain Menggunakan Transistor Bipolar." },
  { "en": "Bagaimana Cara Menggunakan Output Open-Drain?", "id": "Membutuhkan Resistor Pull-Up Eksternal." },
  { "en": "Apa Itu Bus Berbasis Open-Drain?", "id": "Memungkinkan Banyak Perangkat Berbagi Bus." },
  { "en": "Apa Itu Schmitt Trigger?", "id": "Input Dengan Histeresis." },
  { "en": "Apa Fungsi Histeresis?", "id": "Meningkatkan Kekebalan Terhadap Derau." },
  { "en": "Apa Itu One-Shot Multivibrator?", "id": "Menghasilkan Satu Pulsa Dengan Lebar Tetap." },
  { "en": "Apa Itu Astable Multivibrator?", "id": "Osilator Yang Menghasilkan Gelombang Kotak." },
  { "en": "Apa Itu 555 Timer?", "id": "Sirkuit Terpadu Populer Untuk Osilator." },
  { "en": "Apa Itu Bahasa Deskripsi Perangkat Keras (HDL)?", "id": "Bahasa Untuk Mendeskripsikan Sirkuit Digital." },
  { "en": "Sebutkan Dua HDL Paling Populer?", "id": "VHDL Dan Verilog." },
  { "en": "Apa Itu Sintesis?", "id": "Proses Mengubah Kode HDL Menjadi Gerbang." },
  { "en": "Apa Itu Simulasi?", "id": "Memverifikasi Fungsionalitas Desain." },
  { "en": "Apa Itu Sirkuit Terpadu Aplikasi Khusus (ASIC)?", "id": "Chip Yang Didesain Untuk Tugas Tertentu." },
  { "en": "Apa Itu Penempatan Dan Perutean (Place & Route)?", "id": "Proses Mengubah Desain Menjadi Tata Letak." },
  { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Waktu Sirkuit Tanpa Simulasi." },
  { "en": "Apa Itu Jalur Kritis (Critical Path)?", "id": "Jalur Dengan Penundaan Terlama." },
  { "en": "Apa Itu Slack?", "id": "Selisih Waktu Dalam Analisis Waktu." },
  { "en": "Apa Itu Bubble Pushing?", "id": "Metode Untuk Mengubah Representasi Logika." },
  { "en": "Apa Itu Logika Dinamis?", "id": "Menggunakan Kapasitor Untuk Menyimpan Keadaan." },
  { "en": "Apa Itu Logika Domino?", "id": "Jenis Logika Dinamis." },
  { "en": "Apa Itu Clock Gating?", "id": "Menonaktifkan Clock Untuk Menghemat Daya." },
  { "en": "Apa Itu Power Gating?", "id": "Mematikan Suplai Daya Ke Blok." },
  { "en": "Apa Itu Desain Daya Rendah?", "id": "Teknik Untuk Mengurangi Konsumsi Daya." },
  { "en": "Apa Itu Daya Statis?", "id": "Daya Yang Dikonsumsi Saat Diam." },
  { "en": "Apa Itu Daya Dinamis?", "id": "Daya Yang Dikonsumsi Saat Ber-Switching." },
  { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Penyebab Utama Konsumsi Daya Statis." },
  { "en": "Apa Itu Arithmetic Logic Unit (ALU)?", "id": "Bagian CPU Untuk Operasi Aritmetika." },
  { "en": "Apa Itu Barrel Shifter?", "id": "Sirkuit Untuk Pergeseran Bit Cepat." },
  { "en": "Apa Itu Memory?", "id": "Unit Fungsional Untuk Menyimpan Data." },
  { "en": "Apa Itu Static Random-Access Memory (SRAM)?", "id": "Memori Berbasis Latch Atau Flip-Flop." },
  { "en": "Apa Itu Dynamic Random-Access Memory (DRAM)?", "id": "Memori Berbasis Kapasitor." },
  { "en": "Mana Yang Perlu Di-Refresh?", "id": "DRAM Perlu Di-Refresh Secara Periodik." },
  { "en": "Apa Itu Sel Memori?", "id": "Unit Dasar Penyimpanan Satu Bit." },
  { "en": "Apa Itu Sel SRAM 6T?", "id": "Sel SRAM Paling Umum Dengan Enam Transistor." },
  { "en": "Apa Itu Dekoder Alamat?", "id": "Memilih Baris Memori Yang Akan Diakses." },
  { "en": "Apa Itu Sense Amplifier?", "id": "Menguatkan Sinyal Lemah Dari Sel Memori." },
  { "en": "Apa Itu Desain Untuk Pengujian (DFT)?", "id": "Membuat Sirkuit Mudah Diuji." },
  { "en": "Apa Itu Scan Chain?", "id": "Menghubungkan Flip-Flop Menjadi Register Geser." },
  { "en": "Apa Itu Automatic Test Pattern Generation (ATPG)?", "id": "Membuat Vektor Uji Secara Otomatis." },
  { "en": "Apa Itu Built-In Self-Test (BIST)?", "id": "Sirkuit Menguji Dirinya Sendiri." },
  { "en": "Apa Itu Model Kesalahan Stuck-At?", "id": "Asumsi Kesalahan Umum Dalam Pengujian." },
  { "en": "Apa Itu Cakupan Kesalahan (Fault Coverage)?", "id": "Persentase Kesalahan Yang Dapat Dideteksi." },
  { "en": "Apa Itu JTAG (Joint Test Action Group)?", "id": "Standar Untuk Pengujian Papan Sirkuit." },
  { "en": "Apa Itu Boundary Scan?", "id": "Teknik Pengujian Dalam Standar JTAG." },
  { "en": "Apa Itu Test Access Port (TAP)?", "id": "Antarmuka Empat Sinyal JTAG." },
  { "en": "Apa Itu Sistem Berbasis Mikroprosesor?", "id": "Sistem Digital Yang Menggunakan Mikroprosesor." },
  { "en": "Apa Itu Mikroprosesor?", "id": "CPU Dalam Satu Sirkuit Terpadu." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Mikroprosesor Dengan Memori Dan Periferal." },
  { "en": "Apa Itu Central Processing Unit (CPU)?", "id": "Unit Pemroses Sentral." },
  { "en": "Apa Itu Bus Alamat?", "id": "Bus Untuk Memilih Lokasi Memori." },
  { "en": "Apa Itu Bus Data?", "id": "Bus Untuk Mentransfer Data." },
  { "en": "Apa Itu Bus Kontrol?", "id": "Bus Untuk Sinyal Kontrol." },
  { "en": "Apa Itu Siklus Baca Memori?", "id": "Operasi Membaca Data Dari Memori." },
  { "en": "Apa Itu Siklus Tulis Memori?", "id": "Operasi Menulis Data Ke Memori." },
  { "en": "Apa Itu Waktu Akses?", "id": "Waktu Antara Permintaan Dan Respons." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Memori Tunggal Untuk Instruksi Dan Data." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Memori Terpisah Untuk Instruksi Dan Data." },
  { "en": "Apa Itu Pipelining?", "id": "Teknik Untuk Tumpang Tindih Eksekusi." },
  { "en": "Apa Itu Set Instruksi?", "id": "Kumpulan Perintah Yang Dipahami CPU." },
  { "en": "Apa Itu RISC (Reduced Instruction Set Computer)?", "id": "Komputer Dengan Set Instruksi Sederhana." },
  { "en": "Apa Itu CISC (Complex Instruction Set Computer)?", "id": "Komputer Dengan Set Instruksi Kompleks." },
  { "en": "Apa Itu Digital-to-Analog Converter (DAC)?", "id": "Mengubah Sinyal Digital Menjadi Analog." },
  { "en": "Apa Itu Analog-to-Digital Converter (ADC)?", "id": "Mengubah Sinyal Analog Menjadi Digital." },
  { "en": "Apa Itu Resolusi?", "id": "Jumlah Bit Dalam Konversi." },
  { "en": "Apa Itu Kesalahan Kuantisasi?", "id": "Kesalahan Akibat Pembulatan Nilai." },
  { "en": "Apa Itu Laju Sampling?", "id": "Frekuensi Pengambilan Sampel Sinyal." },
  { "en": "Apa Itu Teorema Nyquist?", "id": "Laju Sampling Harus Dua Kali Lipat." },
  { "en": "Apa Itu Aliasing?", "id": "Distorsi Akibat Laju Sampling Rendah." },
  { "en": "Apa Itu Filter Anti-Alias?", "id": "Filter Low-pass Sebelum Proses Sampling." },
  { "en": "Apa Itu Summing Amplifier?", "id": "Penguat Operasional Untuk Menjumlahkan Tegangan." },
  { "en": "Apa Itu R-2R Ladder DAC?", "id": "Jenis DAC Yang Umum." },
  { "en": "Apa Itu Flash ADC?", "id": "Jenis ADC Paling Cepat." },
  { "en": "Apa Itu Successive-Approximation ADC?", "id": "Jenis ADC Yang Umum." },
  { "en": "Apa Itu Logika Kombinatorial?", "id": "Nama Lain Untuk Sirkuit Kombinasional." },
  { "en": "Apa Itu Logika Sekuensial?", "id": "Nama Lain Untuk Sirkuit Sekuensial." },
  { "en": "Apa Itu Pengurangan Keadaan (State Reduction)?", "id": "Menghilangkan Keadaan Redundan Dalam FSM." },
  { "en": "Apa Itu Penugasan Keadaan (State Assignment)?", "id": "Memberi Kode Biner Pada Setiap Keadaan." },
  { "en": "Apa Itu Pengkodean One-Hot?", "id": "Satu Flip-Flop Per Keadaan." },
  { "en": "Apa Keuntungan Pengkodean One-Hot?", "id": "Logika Output Dan Keadaan Berikutnya Sederhana." },
  { "en": "Apa Itu Penghitung Cincin (Ring Counter)?", "id": "Register Geser Dengan Umpan Balik." },
  { "en": "Apa Itu Penghitung Johnson?", "id": "Penghitung Cincin Dengan Umpan Balik Terbalik." },
  { "en": "Apa Nama Lain Penghitung Johnson?", "id": "Twisted Ring Counter." },
  { "en": "Apa Itu Modulus Penghitung?", "id": "Jumlah Keadaan Unik." },
  { "en": "Bagaimana Cara Membuat Penghitung Mod-N?", "id": "Mereset Penghitung Pada Nilai N." },
  { "en": "Apa Itu Penghitung Naik/Turun?", "id": "Dapat Menghitung Dalam Dua Arah." },
  { "en": "Apa Itu Pemuatan Paralel (Parallel Load)?", "id": "Memuat Nilai Awal Ke Penghitung." },
  { "en": "Apa Itu Presettable Counter?", "id": "Penghitung Dengan Kemampuan Pemuatan Paralel." },
  { "en": "Apa Itu Memori Akses Acak (Random-Access Memory)?", "id": "Setiap Lokasi Dapat Diakses." },
  { "en": "Apa Itu Organisasi Memori?", "id": "Struktur Internal Chip Memori." },
  { "en": "Apa Itu Word Line?", "id": "Memilih Baris Sel Memori." },
  { "en": "Apa Itu Bit Line?", "id": "Membaca Atau Menulis Data." },
  { "en": "Apa Itu Sel Memori?", "id": "Sirkuit Yang Menyimpan Satu Bit." },
  { "en": "Apa Itu Ekspansi Memori?", "id": "Meningkatkan Ukuran Atau Lebar Kata." },
  { "en": "Apa Itu Ekspansi Lebar Kata?", "id": "Meningkatkan Jumlah Bit Per Lokasi." },
  { "en": "Apa Itu Ekspansi Ukuran Memori?", "id": "Meningkatkan Jumlah Lokasi Penyimpanan." },
  { "en": "Apa Itu Mask-Programmed ROM?", "id": "Diprogram Selama Proses Manufaktur." },
  { "en": "Apa Itu Programmable ROM (PROM)?", "id": "Dapat Diprogram Sekali Oleh Pengguna." },
  { "en": "Apa Itu Erasable PROM (EPROM)?", "id": "Dapat Dihapus Dengan Sinar Ultraviolet." },
  { "en": "Apa Itu Electrically Erasable PROM (EEPROM)?", "id": "Dapat Dihapus Menggunakan Sinyal Listrik." },
  { "en": "Apa Itu Memori Flash?", "id": "Jenis EEPROM Yang Dihapus Dalam Blok." },
  { "en": "Apa Itu Configurable Logic Block (CLB)?", "id": "Blok Logika Dasar Dalam FPGA Xilinx." },
  { "en": "Apa Isi Dari CLB?", "id": "LUT, Flip-Flop, Dan Multiplexer." },
  { "en": "Apa Itu Routing Channel?", "id": "Jalur Interkoneksi Antara Blok Logika." },
  { "en": "Apa Itu Input/Output Block (IOB)?", "id": "Mengontrol Pin Input/Output FPGA." },
  { "en": "Apa Itu Macrocell?", "id": "Blok Logika Dasar Dalam CPLD." },
  { "en": "Apa Itu Wallace Tree Multiplier?", "id": "Pengganda Kombinasional Berkecepatan Tinggi." },
  { "en": "Apa Itu Penjumlahan Tanda-Besaran?", "id": "Representasi Bilangan Bertanda." },
  { "en": "Apa Itu Floating-Point Number?", "id": "Representasi Bilangan Dengan Notasi Ilmiah." },
  { "en": "Apa Itu Mantissa?", "id": "Bagian Pecahan Dari Bilangan Floating-Point." },
  { "en": "Apa Itu Eksponen?", "id": "Bagian Pangkat Dari Bilangan Floating-Point." },
  { "en": "Apa Itu Standar IEEE 754?", "id": "Standar Untuk Aritmetika Floating-Point." },
  { "en": "Apa Itu Presisi Tunggal (Single Precision)?", "id": "Format Floating-Point 32-bit." },
  { "en": "Apa Itu Presisi Ganda (Double Precision)?", "id": "Format Floating-Point 64-bit." },
  { "en": "Apa Itu Propagasi Sinyal?", "id": "Perambatan Sinyal Melalui Sirkuit." },
  { "en": "Apa Itu Pelanggaran Waktu Setup?", "id": "Data Berubah Terlalu Dekat Sebelum Clock." },
  { "en": "Apa Itu Pelanggaran Waktu Hold?", "id": "Data Berubah Terlalu Cepat Setelah Clock." },
  { "en": "Apa Itu Analisis Jalur Waktu?", "id": "Menghitung Penundaan Total Sepanjang Jalur." },
  { "en": "Apa Itu Titik Awal Jalur?", "id": "Output Flip-Flop Atau Port Input." },
  { "en": "Apa Itu Titik Akhir Jalur?", "id": "Input Flip-Flop Atau Port Output." },
  { "en": "Apa Itu Emitter-Coupled Logic (ECL)?", "id": "Keluarga Logika Berkecepatan Sangat Tinggi." },
  { "en": "Apa Kerugian ECL?", "id": "Konsumsi Daya Sangat Tinggi." },
  { "en": "Apa Itu Gerbang Buffer?", "id": "Gerbang Yang Hanya Menguatkan Sinyal." },
  { "en": "Apa Kegunaan Gerbang Buffer?", "id": "Meningkatkan Kemampuan Penggerak (Drive)." },
  { "en": "Apa Itu Totem-Pole Output?", "id": "Struktur Output Umum Dalam TTL." },
  { "en": "Apa Itu Floating Input?", "id": "Input Yang Tidak Terhubung." },
  { "en": "Bagaimana TTL Memperlakukan Floating Input?", "id": "Sebagai Logika Tinggi." },
  { "en": "Apa Itu Active Low Signal?", "id": "Sinyal Aktif Pada Level Logika Rendah." },
  { "en": "Apa Itu Active High Signal?", "id": "Sinyal Aktif Pada Level Logika Tinggi." },
  { "en": "Apa Itu Level Tegangan Logika?", "id": "Rentang Tegangan Untuk Logika 0 Dan 1." },
  { "en": "Apa Itu VIL (Voltage Input Low)?", "id": "Tegangan Input Maksimum Untuk Logika 0." },
  { "en": "Apa Itu VIH (Voltage Input High)?", "id": "Tegangan Input Minimum Untuk Logika 1." },
  { "en": "Apa Itu VOL (Voltage Output Low)?", "id": "Tegangan Output Maksimum Untuk Logika 0." },
  { "en": "Apa Itu VOH (Voltage Output High)?", "id": "Tegangan Output Minimum Untuk Logika 1." },
  { "en": "Apa Itu Antarmuka Keluarga Logika?", "id": "Menghubungkan Keluarga Logika Yang Berbeda." },
  { "en": "Apa Itu Transceiver?", "id": "Perangkat Dengan Transmitter Dan Receiver." },
  { "en": "Apa Itu Bit Slice?", "id": "Membangun Prosesor Lebar Dari Unit Sempit." },
  { "en": "Apa Itu Arithmetic Logic Unit (ALU) Slice?", "id": "Satu Slice Dari ALU." },
  { "en": "Apa Itu Sirkuit Terintegrasi?", "id": "Banyak Komponen Dalam Satu Chip." },
  { "en": "Apa Itu Skala Integrasi?", "id": "Jumlah Komponen Per Chip." },
  { "en": "Apa Itu SSI (Small-Scale Integration)?", "id": "Beberapa Gerbang." },
  { "en": "Apa Itu MSI (Medium-Scale Integration)?", "id": "Puluhan Hingga Ratusan Gerbang." },
  { "en": "Apa Itu LSI (Large-Scale Integration)?", "id": "Ribuan Gerbang." },
  { "en": "Apa Itu VLSI (Very Large-Scale Integration)?", "id": "Jutaan Atau Milyaran Gerbang." },
  { "en": "Apa Itu Hukum Moore?", "id": "Kepadatan Transistor Berlipat Ganda." },
  { "en": "Apa Itu Latch SR Berbasis NAND?", "id": "Implementasi Latch SR Menggunakan Gerbang NAND." },
  { "en": "Apa Itu Latch SR Berbasis NOR?", "id": "Implementasi Latch SR Menggunakan Gerbang NOR." },
  { "en": "Apa Itu Gated D Latch?", "id": "Latch D Dengan Input Enable." },
  { "en": "Apa Itu Master-Slave Flip-Flop?", "id": "Struktur Flip-Flop Menggunakan Dua Latch." },
  { "en": "Apa Itu Edge-Triggered?", "id": "Perubahan Keadaan Terjadi Pada Tepi Clock." },
  { "en": "Apa Itu Level-Triggered?", "id": "Perubahan Keadaan Terjadi Selama Level Clock." },
  { "en": "Apa Itu Input Sinkron?", "id": "Input Yang Efeknya Tergantung Clock." },
  { "en": "Apa Itu Input Asinkron?", "id": "Input Yang Bekerja Independen Dari Clock." },
  { "en": "Contoh Input Asinkron Adalah Apa?", "id": "Preset Dan Clear." },
  { "en": "Apa Itu State Equation?", "id": "Ekspresi Aljabar Untuk Keadaan Berikutnya." },
  { "en": "Apa Itu Logika Dapat Diprogram?", "id": "Nama Lain Untuk Programmable Logic." },
  { "en": "Apa Itu Antifuse?", "id": "Koneksi Sekali Pakai Dalam Perangkat Logika." },
  { "en": "Apa Itu Sel Memori SRAM?", "id": "Digunakan Untuk Konfigurasi Dalam FPGA." },
  { "en": "Apa Itu Carry Chain?", "id": "Jalur Cepat Untuk Carry Dalam FPGA." },
  { "en": "Apa Itu Hard IP Block?", "id": "Blok Fungsi Tetap Dalam FPGA." },
  { "en": "Contoh Hard IP Adalah Apa?", "id": "Blok Memori, DSP Slice, Prosesor." },
  { "en": "Apa Itu Soft IP Core?", "id": "Desain Yang Diimplementasikan Dalam Logika." },
  { "en": "Apa Itu Debouncing?", "id": "Menghilangkan Transisi Palsu Dari Saklar." },
  { "en": "Bagaimana Cara Melakukan Debouncing?", "id": "Menggunakan Sirkuit RC Atau Logika Digital." },
  { "en": "Apa Itu FIFO (First-In, First-Out)?", "id": "Antrian Data." },
  { "en": "Apa Itu LIFO (Last-In, First-Out)?", "id": "Tumpukan (Stack) Data." },
  { "en": "Apa Itu Shift-and-Add Multiplier?", "id": "Algoritma Dasar Untuk Perkalian Biner." },
  { "en": "Apa Itu Restoring Division?", "id": "Algoritma Dasar Untuk Pembagian Biner." },
  { "en": "Apa Itu Non-Restoring Division?", "id": "Algoritma Pembagian Yang Lebih Cepat." },
  { "en": "Apa Itu Floating Point Unit (FPU)?", "id": "Unit Untuk Aritmetika Floating-Point." },
  { "en": "Apa Itu Persamaan Karakteristik?", "id": "Ekspresi Aljabar Untuk Perilaku Flip-Flop." },
  { "en": "Apa Persamaan Karakteristik Flip-Flop D?", "id": "Q(t+1) = D." },
  { "en": "Apa Persamaan Karakteristik Flip-Flop T?", "id": "Q(t+1) = T XOR Q(t)." },
  { "en": "Apa Itu Tabel Eksitasi?", "id": "Menunjukkan Input Flip-Flop Yang Dibutuhkan." },
  { "en": "Apa Itu Analisis Sirkuit Sekuensial?", "id": "Menentukan Perilaku Sirkuit Dari Diagram." },
  { "en": "Apa Itu Sintesis Sirkuit Sekuensial?", "id": "Merancang Sirkuit Dari Spesifikasi." },
  { "en": "Apa Itu Literal?", "id": "Variabel Atau Komplemennya Dalam Ekspresi." },
  { "en": "Apa Itu Implikan?", "id": "Satu Term Produk Dalam Fungsi Boolean." },
  { "en": "Apa Itu Implikan Prima?", "id": "Implikan Yang Tidak Dapat Disederhanakan." },
  { "en": "Apa Itu Implikan Prima Esensial?", "id": "Implikan Prima Yang Mencakup Minterm." },
  { "en": "Apa Itu Metode Quine-McCluskey?", "id": "Metode Tabular Untuk Penyederhanaan." },
  { "en": "Apa Keuntungan Metode Quine-McCluskey?", "id": "Dapat Diotomatisasi Untuk Banyak Variabel." },
  { "en": "Apa Aturan Pengelompokan Peta Karnaugh?", "id": "Kelompokkan 1, Ukuran Pangkat Dua." },
  { "en": "Apa Itu Kondisi Don't Care?", "id": "Kombinasi Input Yang Tidak Pernah Terjadi." },
  { "en": "Bagaimana Kondisi Don't Care Digunakan?", "id": "Dapat Dianggap 1 Atau 0." },
  { "en": "Apa Itu Active-Low Decoder?", "id": "Output Yang Aktif Adalah Logika 0." },
  { "en": "Apa Itu Gerbang AND Berkabel (Wired-AND)?", "id": "Menghubungkan Output Open-Collector." },
  { "en": "Apa Itu Level Logika?", "id": "Tegangan Yang Mewakili 0 Dan 1." },
  { "en": "Apa Itu Positive Logic?", "id": "Tegangan Tinggi Adalah 1." },
  { "en": "Apa Itu Negative Logic?", "id": "Tegangan Rendah Adalah 1." },
  { "en": "Apa Itu Disipasi Daya?", "id": "Jumlah Daya Yang Digunakan Sirkuit." },
  { "en": "Apa Satuan Disipasi Daya?", "id": "Watt." },
  { "en": "Apa Itu Produk Keterlambatan-Daya?", "id": "Ukuran Kinerja Untuk Keluarga Logika." },
  { "en": "Apa Itu Emitter-Coupled Logic (ECL)?", "id": "Keluarga Logika Non-Saturasi." },
  { "en": "Apa Keuntungan Utama ECL?", "id": "Sangat Cepat." },
  { "en": "Apa Itu Logika NMOS?", "id": "Menggunakan Transistor NMOS Saja." },
  { "en": "Apa Itu Logika PMOS?", "id": "Menggunakan Transistor PMOS Saja." },
  { "en": "Apa Itu Gerbang Transmisi CMOS?", "id": "Saklar Elektronik Menggunakan NMOS Dan PMOS." },
  { "en": "Apa Itu Resistansi On?", "id": "Resistansi Saklar Saat Tertutup." },
  { "en": "Apa Itu Resistansi Off?", "id": "Resistansi Saklar Saat Terbuka." },
  { "en": "Apa Itu Latch SR Ber-Gerbang?", "id": "Latch SR Dengan Input Enable." },
  { "en": "Apa Itu Detektor Tepi?", "id": "Sirkuit Yang Menghasilkan Pulsa Pendek." },
  { "en": "Apa Itu Input Preset?", "id": "Input Asinkron Untuk Menetapkan Q Ke 1." },
  { "en": "Apa Itu Input Clear?", "id": "Input Asinkron Untuk Mereset Q Ke 0." },
  { "en": "Apa Itu Analisis Waktu?", "id": "Menganalisis Keterlambatan Dalam Sirkuit." },
  { "en": "Apa Itu Register Universal?", "id": "Dapat Melakukan Geser Kiri, Kanan, Muat." },
  { "en": "Apa Itu Penghitung Mod-10?", "id": "Penghitung Yang Menghitung Dari 0 Hingga 9." },
  { "en": "Apa Nama Lain Penghitung Mod-10?", "id": "Decade Counter Atau BCD Counter." },
  { "en": "Apa Itu Cascading Counters?", "id": "Menghubungkan Penghitung Untuk Modulus Lebih Besar." },
  { "en": "Apa Itu State Splitting?", "id": "Teknik Dalam Desain Mesin Keadaan." },
  { "en": "Apa Itu Sirkuit Sinkronisasi?", "id": "Menyelaraskan Sinyal Asinkron Dengan Clock." },
  { "en": "Apa Itu Mean Time Between Failures (MTBF)?", "id": "Waktu Rata-rata Antara Kegagalan." },
  { "en": "Bagaimana MTBF Terkait Dengan Metastabilitas?", "id": "MTBF Sinkronisasi Bergantung Pada Frekuensi." },
  { "en": "Apa Itu FIFO (First-In, First-Out)?", "id": "Buffer Antrian." },
  { "en": "Apa Itu Pointer Tulis?", "id": "Menunjuk Ke Lokasi Tulis Berikutnya." },
  { "en": "Apa Itu Pointer Baca?", "id": "Menunjuk Ke Lokasi Baca Berikutnya." },
  { "en": "Kapan FIFO Penuh?", "id": "Saat Pointer Tulis Dan Baca Sama." },
  { "en": "Kapan FIFO Kosong?", "id": "Saat Pointer Tulis Dan Baca Sama." },
  { "en": "Bagaimana Membedakan Penuh Dan Kosong?", "id": "Menggunakan Logika Tambahan Atau Bit Status." },
  { "en": "Apa Itu FIFO Asinkron?", "id": "Membaca Dan Menulis Menggunakan Clock Berbeda." },
  { "en": "Apa Tantangan Desain FIFO Asinkron?", "id": "Sinkronisasi Pointer Antar Domain Clock." },
  { "en": "Mengapa Kode Gray Digunakan Dalam FIFO?", "id": "Untuk Transfer Pointer Yang Andal." },
  { "en": "Apa Itu Parity Generator?", "id": "Sirkuit Yang Menghasilkan Bit Paritas." },
  { "en": "Apa Itu Parity Checker?", "id": "Sirkuit Yang Memeriksa Kesalahan Paritas." },
  { "en": "Apa Itu Kode Hamming?", "id": "Kode Koreksi Kesalahan Bit Tunggal." },
  { "en": "Apa Itu Sindrom?", "id": "Nilai Yang Dihitung Untuk Menemukan Kesalahan." },
  { "en": "Apa Itu Logika Aritmetika?", "id": "Sirkuit Untuk Operasi Matematika." },
  { "en": "Apa Itu Pengurang (Subtractor)?", "id": "Sirkuit Yang Melakukan Pengurangan." },
  { "en": "Bagaimana Membuat Pengurang Dari Penjumlah?", "id": "Menggunakan Dua Komplemen Dari Subtrahend." },
  { "en": "Apa Itu Penjumlah/Pengurang?", "id": "Sirkuit Yang Dapat Melakukan Keduanya." },
  { "en": "Apa Itu Pengganda (Multiplier)?", "id": "Sirkuit Yang Melakukan Perkalian." },
  { "en": "Apa Itu Perkalian Geser-Dan-Tambah?", "id": "Algoritma Dasar Untuk Perkalian." },
  { "en": "Apa Itu Array Multiplier?", "id": "Struktur Kombinasional Untuk Perkalian." },
  { "en": "Apa Itu Read Access Time?", "id": "Waktu Dari Alamat Valid Hingga Data." },
  { "en": "Apa Itu Write Cycle Time?", "id": "Waktu Minimum Antara Operasi Tulis." },
  { "en": "Apa Itu Volatile Memory?", "id": "Kehilangan Data Saat Daya Dimatikan." },
  { "en": "Apa Itu Non-Volatile Memory?", "id": "Menyimpan Data Tanpa Daya." },
  { "en": "Apa Itu Pemetaan Memori?", "id": "Menugaskan Alamat Ke Perangkat Memori." },
  { "en": "Apa Itu Chip Select (CS)?", "id": "Sinyal Untuk Mengaktifkan Chip Memori." },
  { "en": "Apa Itu Output Enable (OE)?", "id": "Sinyal Untuk Mengaktifkan Output Memori." },
  { "en": "Apa Itu Write Enable (WE)?", "id": "Sinyal Untuk Mengaktifkan Operasi Tulis." },
  { "en": "Apa Itu Logika Tiga Tingkat?", "id": "Memungkinkan Tiga Level Logika Berbeda." },
  { "en": "Apa Itu Logika Nilai Ganda?", "id": "Sistem Logika Standar (0 Dan 1)." },
  { "en": "Apa Itu Bahasa Deskripsi Perangkat Keras?", "id": "Contoh: VHDL, Verilog." },
  { "en": "Apa Itu Level Abstraksi?", "id": "Tingkat Detail Dalam Deskripsi Desain." },
  { "en": "Apa Itu Level Perilaku?", "id": "Mendeskripsikan Fungsi Secara Algoritmik." },
  { "en": "Apa Itu Level Aliran Data?", "id": "Mendeskripsikan Transfer Data Antar Register." },
  { "en": "Apa Itu Level Struktural?", "id": "Menghubungkan Komponen Secara Eksplisit." },
  { "en": "Apa Itu Level Saklar?", "id": "Memodelkan Transistor Sebagai Saklar." },
  { "en": "Apa Itu Sintesis Logika?", "id": "Proses Otomatis Mengubah HDL Ke Gerbang." },
  { "en": "Apa Itu Inferensi?", "id": "Alat Sintesis Mengenali Struktur." },
  { "en": "Apa Itu Optimisasi Logika?", "id": "Mengurangi Area Atau Penundaan Sirkuit." },
  { "en": "Apa Itu Pemetaan Teknologi?", "id": "Memetakan Gerbang Logika Ke Sel Pustaka." },
  { "en": "Apa Itu Sel Standar?", "id": "Implementasi Gerbang Logika Pra-desain." },
  { "en": "Apa Itu Timing Simulation?", "id": "Simulasi Yang Mencakup Penundaan Propagasi." },
  { "en": "Apa Itu Functional Simulation?", "id": "Simulasi Tanpa Memperhitungkan Waktu." },
  { "en": "Apa Itu Testbench?", "id": "Kode HDL Untuk Memverifikasi Desain." },
  { "en": "Apa Itu Stimulus?", "id": "Input Yang Diterapkan Ke Desain." },
  { "en": "Apa Itu Respons?", "id": "Output Dari Desain." },
  { "en": "Apa Itu Verifikasi?", "id": "Proses Memastikan Desain Benar." },
  { "en": "Apa Itu Penegasan (Assertion)?", "id": "Pernyataan Yang Memeriksa Perilaku." },
  { "en": "Apa Itu Cakupan Kode (Code Coverage)?", "id": "Ukuran Baris Kode Yang Dieksekusi." },
  { "en": "Apa Itu Cakupan Fungsional?", "id": "Ukuran Fitur Fungsional Yang Diuji." },
  { "en": "Apa Itu Race Condition?", "id": "Output Bergantung Pada Urutan Peristiwa." },
  { "en": "Apa Itu Latch Transparan?", "id": "Output Mengikuti Input Saat Enable." },
  { "en": "Apa Itu Sinyal Don't Care?", "id": "Nilai Sinyal Tidak Penting." },
  { "en": "Apa Itu Buffer Tiga Keadaan?", "id": "Buffer Dengan Output Impedansi Tinggi." },
  { "en": "Apa Itu Bus Contention?", "id": "Dua Driver Mencoba Menggerakkan Bus." },
  { "en": "Apa Itu Resistor?", "id": "Komponen Pasif Yang Menahan Arus." },
  { "en": "Apa Itu Kapasitor?", "id": "Komponen Pasif Yang Menyimpan Muatan." },
  { "en": "Apa Itu Induktor?", "id": "Komponen Pasif Yang Menyimpan Energi." },
  { "en": "Apa Itu Transistor?", "id": "Perangkat Semikonduktor Untuk Amplifikasi." },
  { "en": "Apa Itu Dioda?", "id": "Komponen Yang Melewatkan Arus Satu Arah." },
  { "en": "Apa Itu Logika Dioda-Transistor (DTL)?", "id": "Keluarga Logika Menggunakan Dioda Dan Transistor." },
  { "en": "Apa Itu Logika Resistor-Transistor (RTL)?", "id": "Keluarga Logika Menggunakan Resistor Dan Transistor." },
  { "en": "Apa Itu Fan-In?", "id": "Jumlah Input Ke Sebuah Gerbang Logika." },
  { "en": "Apa Itu Sirkuit Terintegrasi (IC)?", "id": "Nama Lain Untuk Chip Semikonduktor." },
  { "en": "Apa Itu Wafer Silikon?", "id": "Bahan Dasar Untuk Membuat Sirkuit Terpadu." },
  { "en": "Apa Itu Fotolitografi?", "id": "Proses Untuk Membuat Pola Pada Wafer." },
  { "en": "Apa Itu Etsa?", "id": "Menghilangkan Material Secara Selektif." },
  { "en": "Apa Itu Doping?", "id": "Menambahkan Pengotor Untuk Mengubah Konduktivitas." },
  { "en": "Apa Itu Semikonduktor Tipe-N?", "id": "Memiliki Kelebihan Elektron." },
  { "en": "Apa Itu Semikonduktor Tipe-P?", "id": "Memiliki Kelebihan Lubang (Hole)." },
  { "en": "Apa Itu Sambungan P-N?", "id": "Batas Antara Material Tipe-P Dan Tipe-N." },
  { "en": "Apa Itu Daerah Deplesi?", "id": "Wilayah Di Sekitar Sambungan P-N." },
  { "en": "Apa Itu Transistor Efek Medan (FET)?", "id": "Transistor Yang Dikontrol Oleh Tegangan." },
  { "en": "Apa Itu MOSFET (Metal-Oxide-Semiconductor FET)?", "id": "Jenis Transistor Efek Medan Yang Umum." },
  { "en": "Apa Tiga Terminal MOSFET?", "id": "Gerbang (Gate), Sumber (Source), Saluran (Drain)." },
  { "en": "Apa Itu NMOS?", "id": "MOSFET Tipe-N." },
  { "en": "Apa Itu PMOS?", "id": "MOSFET Tipe-P." },
  { "en": "Mengapa CMOS (Complementary MOS) Populer?", "id": "Karena Konsumsi Daya Statisnya Rendah." },
  { "en": "Apa Itu Gerbang Inverter CMOS?", "id": "Terdiri Dari Satu NMOS Dan Satu PMOS." },
  { "en": "Apa Itu Gerbang NAND CMOS?", "id": "Dua NMOS Seri, Dua PMOS Paralel." },
  { "en": "Apa Itu Gerbang NOR CMOS?", "id": "Dua NMOS Paralel, Dua PMOS Seri." },
  { "en": "Apa Itu Universalitas Gerbang NAND?", "id": "Semua Fungsi Logika Dapat Dibuat." },
  { "en": "Apa Itu Universalitas Gerbang NOR?", "id": "Semua Fungsi Logika Dapat Dibuat." },
  { "en": "Apa Itu Teorema Shannon?", "id": "Fungsi Boolean Apapun Dapat Direpresentasikan." },
  { "en": "Apa Itu Bentuk Kanonik?", "id": "Representasi Standar Dari Fungsi Boolean." },
  { "en": "Apa Itu Sum-of-Minterms?", "id": "Bentuk Kanonik SOP." },
  { "en": "Apa Itu Product-of-Maxterms?", "id": "Bentuk Kanonik POS." },
  { "en": "Apa Itu Dont Care Condition?", "id": "Output Tidak Penting Untuk Kombinasi." },
  { "en": "Apa Itu Diagram Waktu?", "id": "Menunjukkan Nilai Sinyal Terhadap Waktu." },
  { "en": "Apa Itu Siklus Clock?", "id": "Periode Sinyal Clock." },
  { "en": "Apa Itu Siklus Tugas (Duty Cycle)?", "id": "Persentase Waktu Sinyal Aktif." },
  { "en": "Apa Siklus Tugas 50%?", "id": "Waktu Aktif Sama Dengan Waktu Tidak Aktif." },
  { "en": "Apa Itu Frekuensi?", "id": "Jumlah Siklus Per Detik." },
  { "en": "Apa Itu Redundansi Logika?", "id": "Term Tambahan Untuk Menghilangkan Hazard." },
  { "en": "Apa Itu Asynchronous Sequential Circuit?", "id": "Sirkuit Sekuensial Tanpa Clock." },
  { "en": "Apa Itu Race Condition?", "id": "Output Bergantung Pada Urutan Penundaan." },
  { "en": "Apa Itu Critical Race?", "id": "Race Condition Yang Menyebabkan Keadaan Salah." },
  { "en": "Apa Itu Non-Critical Race?", "id": "Race Condition Yang Mencapai Keadaan Benar." },
  { "en": "Apa Itu Siklus?", "id": "Sirkuit Asinkron Berosilasi Antar Keadaan." },
  { "en": "Apa Itu Desain Tahan Hazard?", "id": "Desain Yang Menghilangkan Kemungkinan Hazard." },
  { "en": "Apa Itu Clock Domain?", "id": "Bagian Sirkuit Yang Digerakkan Clock." },
  { "en": "Apa Itu Clock Domain Crossing (CDC)?", "id": "Transfer Sinyal Antar Domain Clock." },
  { "en": "Apa Itu Binary-to-Gray Converter?", "id": "Sirkuit Untuk Mengubah Kode Biner." },
  { "en": "Apa Itu Gray-to-Binary Converter?", "id": "Sirkuit Untuk Mengubah Kode Gray." },
  { "en": "Apa Itu Pengganda Biner?", "id": "Sirkuit Untuk Perkalian Biner." },
  { "en": "Apa Itu Array Multiplier?", "id": "Implementasi Pengganda Menggunakan Array." },
  { "en": "Apa Itu Pembagi Biner?", "id": "Sirkuit Untuk Pembagian Biner." },
  { "en": "Apa Itu Algoritma Pembagian Restoring?", "id": "Algoritma Pembagian Biner." },
  { "en": "Apa Itu Algoritma Pembagian Non-Restoring?", "id": "Algoritma Pembagian Yang Lebih Cepat." },
  { "en": "Apa Itu Floating Point Arithmetic?", "id": "Aritmetika Untuk Bilangan Real." },
  { "en": "Apa Itu Satuan Logika Dapat Diprogram (PLD)?", "id": "Nama Lain Programmable Logic Device." },
  { "en": "Apa Itu ROM (Read-Only Memory) Lookup Table?", "id": "Implementasi Fungsi Logika Menggunakan ROM." },
  { "en": "Apa Itu RAM (Random-Access Memory) Statis?", "id": "Nama Lain Untuk SRAM." },
  { "en": "Apa Itu RAM (Random-Access Memory) Dinamis?", "id": "Nama Lain Untuk DRAM." },
  { "en": "Apa Itu Sel Memori?", "id": "Unit Penyimpanan Dasar." },
  { "en": "Apa Itu Antarmuka Memori?", "id": "Sinyal Untuk Mengontrol Akses Memori." },
  { "en": "Apa Itu Chip Enable?", "id": "Sinyal Untuk Mengaktifkan Chip." },
  { "en": "Apa Itu Output Enable?", "id": "Sinyal Untuk Mengaktifkan Output Buffer." },
  { "en": "Apa Itu Write Enable?", "id": "Sinyal Untuk Mengontrol Operasi Tulis." },
  { "en": "Apa Itu Power-On Reset (POR)?", "id": "Sirkuit Untuk Mereset Saat Daya Dinyalakan." },
  { "en": "Apa Itu Brown-Out Detection?", "id": "Mendeteksi Penurunan Tegangan Suplai." },
  { "en": "Apa Itu Watchdog Timer?", "id": "Timer Untuk Mereset Sistem." },
  { "en": "Apa Itu Level Shifting?", "id": "Mengubah Level Tegangan Logika." },
  { "en": "Apa Itu Gerbang Logika Schmitt Trigger?", "id": "Gerbang Dengan Input Histeresis." },
  { "en": "Apa Itu Open-Circuit?", "id": "Koneksi Yang Terputus." },
  { "en": "Apa Itu Short-Circuit?", "id": "Koneksi Impedansi Rendah." },
  { "en": "Apa Itu Logika Relay?", "id": "Menggunakan Relay Elektromekanis." },
  { "en": "Apa Itu Ladder Logic?", "id": "Bahasa Pemrograman Grafis Untuk PLC." },
  { "en": "Apa Itu Programmable Logic Controller (PLC)?", "id": "Komputer Digital Untuk Otomasi." },
  { "en": "Apa Itu Multiplexing Tampilan?", "id": "Menggerakkan Banyak Tampilan Dengan Pin." },
  { "en": "Apa Itu Keyboard Scanning?", "id": "Mendeteksi Penekanan Tombol Dalam Matriks." },
  { "en": "Apa Itu Serial Communication?", "id": "Mengirim Data Bit Demi Bit." },
  { "en": "Apa Itu Parallel Communication?", "id": "Mengirim Banyak Bit Sekaligus." },
  { "en": "Apa Itu Universal Asynchronous Receiver-Transmitter (UART)?", "id": "Sirkuit Untuk Komunikasi Serial Asinkron." },
  { "en": "Apa Itu Baud Rate?", "id": "Tingkat Transmisi Simbol." },
  { "en": "Apa Itu Protokol Start-Stop?", "id": "Digunakan Dalam Komunikasi Asinkron." },
  { "en": "Apa Itu Bit Awal (Start Bit)?", "id": "Menandakan Awal Transmisi." },
  { "en": "Apa Itu Bit Akhir (Stop Bit)?", "id": "Menandakan Akhir Transmisi." },
  { "en": "Apa Itu Antarmuka RS-232?", "id": "Standar Komunikasi Serial." },
  { "en": "Apa Itu Error Framing?", "id": "Kesalahan Dalam Bit Awal/Akhir." },
  { "en": "Apa Itu Error Overrun?", "id": "Data Diterima Terlalu Cepat." },
  { "en": "Apa Itu Error Parity?", "id": "Kesalahan Yang Dideteksi Bit Paritas." },
  { "en": "Apa Itu First-In, First-Out (FIFO) Buffer?", "id": "Buffer Untuk Komunikasi Asinkron." },
  { "en": "Apa Itu Gerbang Logika Kawat?", "id": "Implementasi Logika Dengan Menghubungkan Output." },
  { "en": "Apa Itu Dot Product?", "id": "Operasi Vektor." },
  { "en": "Apa Itu Logika Kombinasi?", "id": "Nama Lain Sirkuit Kombinasional." },
  { "en": "Apa Itu Logika Sekuensial?", "id": "Nama Lain Sirkuit Sekuensial." },
  { "en": "Apa Itu Diagram Blok?", "id": "Representasi Grafis Tingkat Tinggi." },
  { "en": "Apa Itu Skematik?", "id": "Representasi Grafis Rinci." },
  { "en": "Apa Itu Tata Letak (Layout)?", "id": "Representasi Fisik Sirkuit." },
  { "en": "Apa Itu Penundaan Gerbang?", "id": "Waktu Tunda Melalui Gerbang Logika." },
  { "en": "Apa Itu Penundaan Kawat?", "id": "Waktu Tunda Sinyal Melalui Kawat." },
  { "en": "Apa Itu Jalur Logika?", "id": "Rantai Gerbang Logika." },
  { "en": "Apa Itu Kedalaman Logika?", "id": "Jumlah Gerbang Dalam Jalur Terpanjang." },
  { "en": "Apa Itu Fanout Derating?", "id": "Penundaan Meningkat Dengan Fanout." },
  { "en": "Apa Itu Buffer?", "id": "Gerbang Untuk Menguatkan Sinyal." },
  { "en": "Apa Itu Tri-State Buffer?", "id": "Buffer Dengan Output Impedansi Tinggi." },
  { "en": "Apa Itu Bus Driver?", "id": "Buffer Untuk Menggerakkan Bus." },
  { "en": "Apa Itu Bus Multiplexing?", "id": "Berbagi Jalur Fisik Untuk Alamat Dan Data." },
  { "en": "Apa Itu Arbitrasi Bus?", "id": "Proses Mengontrol Akses Ke Bus." },
  { "en": "Apa Itu Bus Master?", "id": "Perangkat Yang Memulai Transfer Data." },
  { "en": "Apa Itu Bus Slave?", "id": "Perangkat Yang Merespons Permintaan Master." },
  { "en": "Apa Itu Bus Grant?", "id": "Sinyal Yang Memberikan Izin Akses." },
  { "en": "Apa Itu Bus Request?", "id": "Sinyal Untuk Meminta Akses Bus." },
  { "en": "Apa Itu Daisy Chain Arbitration?", "id": "Skema Prioritas Berbasis Rantai." },
  { "en": "Apa Itu Polling Arbitration?", "id": "Kontroler Memeriksa Setiap Perangkat Secara Berurutan." },
  { "en": "Apa Itu Independent Request Arbitration?", "id": "Setiap Perangkat Memiliki Jalur Permintaan Sendiri." },
  { "en": "Apa Itu Bus Sinkron?", "id": "Transfer Disinkronkan Dengan Sinyal Clock." },
  { "en": "Apa Itu Bus Asinkron?", "id": "Transfer Menggunakan Sinyal Handshake." },
  { "en": "Apa Itu Handshaking?", "id": "Protokol Sinyal Permintaan Dan Pengakuan." },
  { "en": "Apa Itu Full Handshake?", "id": "Menggunakan Dua Sinyal (Request, Acknowledge)." },
  { "en": "Apa Itu Semi-Handshake?", "id": "Menggunakan Satu Sinyal Kontrol." },
  { "en": "Apa Itu Desain Logika Tiga Nilai?", "id": "Menggunakan Nilai 0, 1, Dan X." },
  { "en": "Apa Arti 'X' Dalam Simulasi?", "id": "Nilai Logika Yang Tidak Diketahui." },
  { "en": "Apa Itu Driving Strength?", "id": "Kemampuan Output Menggerakkan Sinyal." },
  { "en": "Sebutkan Contoh Driving Strength?", "id": "Strong, Weak, High Impedance." },
  { "en": "Apa Itu Standard Delay Format (SDF)?", "id": "Format File Untuk Anotasi Waktu." },
  { "en": "Apa Itu Back-Annotation?", "id": "Menerapkan Informasi Waktu Ke Desain." },
  { "en": "Apa Itu Pipelining?", "id": "Memecah Operasi Menjadi Tahapan." },
  { "en": "Apa Itu Pipeline Stage?", "id": "Satu Langkah Dalam Operasi Pipelined." },
  { "en": "Apa Itu Pipeline Register?", "id": "Menyimpan Hasil Antara Tahapan." },
  { "en": "Apa Itu Pipeline Hazard?", "id": "Kondisi Yang Mencegah Eksekusi." },
  { "en": "Apa Itu Structural Hazard?", "id": "Dua Instruksi Membutuhkan Sumber Daya Sama." },
  { "en": "Apa Itu Data Hazard?", "id": "Instruksi Bergantung Pada Hasil Instruksi." },
  { "en": "Apa Itu Control Hazard (Branch Hazard)?", "id": "Instruksi Percabangan Mengganggu Aliran." },
  { "en": "Apa Itu Pipeline Stall (Bubble)?", "id": "Penundaan Yang Dimasukkan Ke Dalam Pipeline." },
  { "en": "Apa Itu Data Forwarding (Bypassing)?", "id": "Meneruskan Hasil Langsung Ke Tahap." },
  { "en": "Apa Itu Branch Prediction?", "id": "Menebak Arah Percabangan." },
  { "en": "Apa Itu Delay Slot?", "id": "Instruksi Yang Dieksekusi Terlepas Dari." },
  { "en": "Apa Itu Superpipelining?", "id": "Pipeline Dengan Jumlah Tahapan Sangat Banyak." },
  { "en": "Apa Itu Superscalar Architecture?", "id": "Memiliki Beberapa Pipeline Paralel." },
  { "en": "Apa Itu Issue Width?", "id": "Jumlah Instruksi Yang Dapat Dimulai." },
  { "en": "Apa Itu Out-of-Order Execution?", "id": "Mengeksekusi Instruksi Tidak Sesuai Urutan." },
  { "en": "Apa Itu Register Renaming?", "id": "Menghilangkan Dependensi Nama Palsu." },
  { "en": "Apa Itu Reorder Buffer?", "id": "Menyimpan Hasil Untuk Eksekusi In-Order." },
  { "en": "Apa Itu Very Long Instruction Word (VLIW)?", "id": "Arsitektur Dengan Instruksi Paralel Eksplisit." },
  { "en": "Apa Itu Logika Dapat Dikonfigurasi Ulang?", "id": "Perangkat Keras Yang Fungsinya Dapat Diubah." },
  { "en": "Apa Itu Fine-Grained Reconfigurability?", "id": "Konfigurasi Pada Tingkat Gerbang." },
  { "en": "Apa Itu Coarse-Grained Reconfigurability?", "id": "Konfigurasi Pada Tingkat Blok Fungsional." },
  { "en": "Apa Itu Pemetaan Sirkuit?", "id": "Memetakan Desain Logika Ke Perangkat." },
  { "en": "Apa Itu Teknologi Sel?", "id": "Pustaka Komponen Logika Dasar." },
  { "en": "Apa Itu Desain Full Custom?", "id": "Setiap Transistor Didesain Secara Manual." },
  { "en": "Apa Itu Desain Semi-Custom?", "id": "Menggunakan Sel Standar Dan Blok IP." },
  { "en": "Apa Itu Standard Cell?", "id": "Gerbang Logika Dengan Tata Letak Tetap." },
  { "en": "Apa Itu Gate Array?", "id": "Array Transistor Yang Belum Dikonfigurasi." },
  { "en": "Apa Itu Antifuse?", "id": "Teknologi Koneksi Sekali Pakai." },
  { "en": "Apa Itu Sel Memori Konfigurasi?", "id": "Sel SRAM Untuk Menyimpan Konfigurasi." },
  { "en": "Apa Itu Bitstream?", "id": "File Yang Digunakan Untuk Mengkonfigurasi FPGA." },
  { "en": "Apa Itu JTAG Programming?", "id": "Mengkonfigurasi Perangkat Melalui Port JTAG." },
  { "en": "Apa Itu In-System Programming (ISP)?", "id": "Memprogram Perangkat Saat Terpasang." },
  { "en": "Apa Itu Soft Core Processor?", "id": "Prosesor Yang Diimplementasikan Dalam Logika." },
  { "en": "Apa Itu Hard Core Processor?", "id": "Blok Prosesor Fisik Di Dalam Chip." },
  { "en": "Apa Itu System-on-Chip (SoC)?", "id": "Seluruh Sistem Dalam Satu Sirkuit Terpadu." },
  { "en": "Apa Itu Intellectual Property (IP) Core?", "id": "Blok Desain Yang Dapat Digunakan Kembali." },
  { "en": "Apa Itu Hard IP?", "id": "IP Dalam Bentuk Tata Letak Fisik." },
  { "en": "Apa Itu Soft IP?", "id": "IP Dalam Bentuk Kode HDL." },
  { "en": "Apa Itu Firm IP?", "id": "IP Dalam Bentuk Netlist." },
  { "en": "Apa Itu Network-on-Chip (NoC)?", "id": "Jaringan Komunikasi Di Dalam Chip." },
  { "en": "Apa Itu Router NoC?", "id": "Mengalihkan Paket Antara Node." },
  { "en": "Apa Itu Topologi NoC?", "id": "Struktur Koneksi (Mesh, Torus)." },
  { "en": "Apa Itu Flit?", "id": "Flow Control Digit." },
  { "en": "Apa Itu Wormhole Routing?", "id": "Teknik Perutean Paket." },
  { "en": "Apa Itu Verifikasi Formal?", "id": "Menggunakan Bukti Matematis Untuk Verifikasi." },
  { "en": "Apa Itu Model Checking?", "id": "Memeriksa Apakah Model Memenuhi Properti." },
  { "en": "Apa Itu Equivalence Checking?", "id": "Membandingkan Dua Desain Secara Fungsional." },
  { "en": "Apa Itu Property Specification Language (PSL)?", "id": "Bahasa Untuk Menulis Properti." },
  { "en": "Apa Itu SystemVerilog Assertions (SVA)?", "id": "Fitur Penegasan Dalam SystemVerilog." },
  { "en": "Apa Itu Sifat Liveness?", "id": "Menyatakan Sesuatu Yang Baik Akhirnya." },
  { "en": "Apa Itu Sifat Safety?", "id": "Menyatakan Sesuatu Yang Buruk Tidak." },
  { "en": "Apa Itu Counterexample?", "id": "Jejak Yang Menunjukkan Pelanggaran." },
  { "en": "Apa Itu Desain Tahan Kesalahan?", "id": "Desain Yang Dapat Mentolerir Kegagalan." },
  { "en": "Apa Itu Redundansi?", "id": "Duplikasi Komponen Untuk Keandalan." },
  { "en": "Apa Itu Triple Modular Redundancy (TMR)?", "id": "Tiga Modul Identik Dengan Pemilih." },
  { "en": "Apa Itu Majority Voter?", "id": "Memilih Output Yang Paling Umum." },
  { "en": "Apa Itu Single Event Upset (SEU)?", "id": "Perubahan Bit Akibat Radiasi." },
  { "en": "Apa Itu Error Correction Code (ECC)?", "id": "Kode Untuk Memperbaiki Kesalahan Data." },
  { "en": "Apa Itu Scrubbing Memori?", "id": "Secara Periodik Membaca Dan Mengoreksi." },
  { "en": "Apa Itu Logika Fuzzy?", "id": "Logika Yang Menangani Nilai Antara." },
  { "en": "Apa Itu Himpunan Fuzzy?", "id": "Himpunan Dengan Derajat Keanggotaan." },
  { "en": "Apa Itu Fuzzifikasi?", "id": "Mengubah Input Krisp Menjadi Fuzzy." },
  { "en": "Apa Itu Defuzzifikasi?", "id": "Mengubah Output Fuzzy Menjadi Krisp." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi Terinspirasi Dari Otak." },
  { "en": "Apa Itu Neuron?", "id": "Unit Pemrosesan Dasar." },
  { "en": "Apa Itu Fungsi Aktivasi?", "id": "Fungsi Non-linier Dalam Neuron." },
  { "en": "Apa Itu Perceptron?", "id": "Bentuk Paling Sederhana Dari Jaringan." },
  { "en": "Apa Itu Jaringan Umpan Maju (Feedforward)?", "id": "Koneksi Mengalir Dalam Satu Arah." },
  { "en": "Apa Itu Backpropagation?", "id": "Algoritma Pelatihan Untuk Jaringan Saraf." },
  { "en": "Apa Itu Desain Logika Reversibel?", "id": "Logika Dimana Input Dapat Dipulihkan." },
  { "en": "Apa Itu Gerbang Toffoli?", "id": "Gerbang Tiga-Qubit Universal." },
  { "en": "Apa Itu Gerbang Fredkin?", "id": "Gerbang Tiga-Bit Reversibel." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Menggunakan Prinsip Kuantum." },
  { "en": "Apa Itu Qubit?", "id": "Unit Dasar Informasi Kuantum." },
  { "en": "Apa Itu Superposisi?", "id": "Qubit Dapat Berada Dalam Banyak Keadaan." },
  { "en": "Apa Itu Entanglement?", "id": "Keterkaitan Antar Qubit." },
  { "en": "Apa Itu Gerbang Kuantum?", "id": "Operasi Pada Qubit." },
  { "en": "Apa Itu Gerbang Hadamard?", "id": "Menciptakan Superposisi." },
  { "en": "Apa Itu Gerbang CNOT (Controlled-NOT)?", "id": "Gerbang Kuantum Dua-Qubit." },
  { "en": "Apa Itu Algoritma Shor?", "id": "Algoritma Kuantum Untuk Pemfaktoran." },
  { "en": "Apa Itu Algoritma Grover?", "id": "Algoritma Kuantum Untuk Pencarian." },
  { "en": "Apa Itu Dekokerensi Kuantum?", "id": "Kehilangan Sifat Kuantum Akibat Interaksi." },
  { "en": "Apa Itu Komputasi Adiabatik?", "id": "Bentuk Komputasi Kuantum." },
  { "en": "Apa Itu Logika Asinkron?", "id": "Sirkuit Tanpa Sinyal Clock Global." },
  { "en": "Apa Itu Bundled-Data?", "id": "Sinyal Permintaan Dikirim Bersama Data." },
  { "en": "Apa Itu Dual-Rail Encoding?", "id": "Menggunakan Dua Kawat Untuk Sinyal." },
  { "en": "Apa Itu Level-Encoded Dual-Rail?", "id": "Salah Satu Kawat Tinggi." },
  { "en": "Apa Itu Transition Signaling?", "id": "Transisi Sinyal Menunjukkan Data." },
  { "en": "Apa Itu Sirkuit Indikasi Penyelesaian?", "id": "Menunjukkan Kapan Operasi Selesai." },
  { "en": "Apa Keuntungan Desain Asinkron?", "id": "Konsumsi Daya Rendah, Kecepatan Rata-rata." },
  { "en": "Apa Kerugian Desain Asinkron?", "id": "Desain Lebih Sulit Dan Kompleks." },
  { "en": "Apa Itu Pemodelan Waktu?", "id": "Mendeskripsikan Penundaan Dalam Desain." },
  { "en": "Apa Itu Waktu Naik (Rise Time)?", "id": "Waktu Transisi Dari Rendah Ke Tinggi." },
  { "en": "Apa Itu Waktu Turun (Fall Time)?", "id": "Waktu Transisi Dari Tinggi Ke Rendah." },
  { "en": "Apa Itu Overshoot?", "id": "Sinyal Melebihi Level Tegangan Stabilnya." },
  { "en": "Apa Itu Undershoot?", "id": "Sinyal Turun Di Bawah Level Tegangan." },
  { "en": "Apa Itu Ringing?", "id": "Osilasi Sinyal Di Sekitar Level Stabil." },
  { "en": "Apa Itu Keterlambatan Waktu?", "id": "Waktu Tunda Antara Dua Peristiwa." },
  { "en": "Apa Itu Setup Time Violation?", "id": "Data Berubah Terlalu Dekat Dengan Clock." },
  { "en": "Apa Itu Hold Time Violation?", "id": "Data Berubah Terlalu Cepat Setelah Clock." },
  { "en": "Apa Itu Pemodelan Kawat?", "id": "Representasi Matematis Dari Interkoneksi." },
  { "en": "Apa Itu Model Kawat Ideal?", "id": "Kawat Tanpa Penundaan Atau Distorsi." },
  { "en": "Apa Itu Model Kawat Kapasitif?", "id": "Memodelkan Kawat Sebagai Kapasitor." },
  { "en": "Apa Itu Model Kawat RC?", "id": "Memodelkan Kawat Dengan Resistor Dan Kapasitor." },
  { "en": "Apa Itu Model Kawat RLC?", "id": "Menambahkan Induktansi Ke Model." },
  { "en": "Apa Itu Garis Transmisi?", "id": "Model Kawat Untuk Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Garis Transmisi Tak Terhingga." },
  { "en": "Apa Itu Pantulan Sinyal?", "id": "Terjadi Akibat Ketidakcocokan Impedansi." },
  { "en": "Apa Itu Terminasi?", "id": "Menambahkan Resistor Untuk Mencocokkan Impedansi." },
  { "en": "Apa Itu Terminasi Seri?", "id": "Resistor Ditempatkan Dekat Sumber." },
  { "en": "Apa Itu Terminasi Paralel?", "id": "Resistor Ditempatkan Di Ujung." },
  { "en": "Apa Itu Crosstalk?", "id": "Kopling Antara Jalur Sinyal Berdekatan." },
  { "en": "Apa Itu Kopling Kapasitif?", "id": "Kopling Melalui Medan Listrik." },
  { "en": "Apa Itu Kopling Induktif?", "id": "Kopling Melalui Medan Magnet." },
  { "en": "Apa Itu Integritas Sinyal?", "id": "Menjaga Kualitas Sinyal Listrik." },
  { "en": "Apa Itu Diagram Mata?", "id": "Alat Visualisasi Untuk Integritas Sinyal." },
  { "en": "Apa Itu Integritas Daya?", "id": "Menjaga Suplai Daya Tetap Bersih." },
  { "en": "Apa Itu Ground Bounce?", "id": "Fluktuasi Tegangan Pada Jalur Ground." },
  { "en": "Apa Itu Kapasitor Decoupling?", "id": "Menyediakan Muatan Lokal Untuk Sirkuit." },
  { "en": "Apa Itu Jaringan Distribusi Daya (PDN)?", "id": "Jaringan Yang Mendistribusikan Daya." },
  { "en": "Apa Itu Impedansi Target?", "id": "Impedansi PDN Maksimum Yang Diizinkan." },
  { "en": "Apa Itu Kompatibilitas Elektromagnetik (EMC)?", "id": "Kemampuan Perangkat Berfungsi." },
  { "en": "Apa Itu Interferensi Elektromagnetik (EMI)?", "id": "Gangguan Elektromagnetik Yang Tidak Diinginkan." },
  { "en": "Apa Itu Emisi?", "id": "Pelepasan Energi Elektromagnetik." },
  { "en": "Apa Itu Kekebalan (Immunity)?", "id": "Kemampuan Menahan Gangguan." },
  { "en": "Apa Itu Pelindung (Shielding)?", "id": "Menggunakan Kandang Konduktif Untuk Memblokir." },
  { "en": "Apa Itu Pemfilteran?", "id": "Menekan Derau Pada Kabel." },
  { "en": "Apa Itu Pembumian (Grounding)?", "id": "Menyediakan Jalur Kembali Yang Aman." },
  { "en": "Apa Itu Logika Diode-Transistor (DTL)?", "id": "Keluarga Logika Awal." },
  { "en": "Apa Itu High-Threshold Logic (HTL)?", "id": "Varian DTL Untuk Lingkungan Bising." },
  { "en": "Apa Itu Integrated Injection Logic (I2L)?", "id": "Keluarga Logika Bipolar Kepadatan Tinggi." },
  { "en": "Apa Itu Level Shifter?", "id": "Mengubah Sinyal Antara Keluarga Logika." },
  { "en": "Apa Itu Skalabilitas Teknologi?", "id": "Kemampuan Mengecilkan Ukuran Transistor." },
  { "en": "Apa Itu Skala Dennard?", "id": "Aturan Penskalaan Untuk Transistor MOSFET." },
  { "en": "Apa Itu Efek Kanal Pendek?", "id": "Perilaku Non-ideal Transistor Kecil." },
  { "en": "Apa Itu Drain-Induced Barrier Lowering (DIBL)?", "id": "Contoh Efek Kanal Pendek." },
  { "en": "Apa Itu Kecepatan Saturasi?", "id": "Kecepatan Maksimum Pembawa Muatan." },
  { "en": "Apa Itu Tegangan Ambang (Threshold Voltage)?", "id": "Tegangan Untuk Menyalakan Transistor." },
  { "en": "Apa Itu Arus Sub-Ambang?", "id": "Arus Bocor Saat Transistor Mati." },
  { "en": "Apa Itu FinFET?", "id": "Transistor Tiga Dimensi." },
  { "en": "Apa Itu Gate-All-Around (GAA) FET?", "id": "Arsitektur Transistor Masa Depan." },
  { "en": "Apa Itu Interkoneksi?", "id": "Kawat Logam Yang Menghubungkan Transistor." },
  { "en": "Apa Itu Elektromigrasi?", "id": "Degradasi Kawat Akibat Arus Tinggi." },
  { "en": "Apa Itu Dielektrik K Rendah?", "id": "Isolator Untuk Mengurangi Kapasitansi." },
  { "en": "Apa Itu Tembaga?", "id": "Logam Utama Untuk Interkoneksi Modern." },
  { "en": "Apa Itu Proses Damascene?", "id": "Teknik Fabrikasi Untuk Interkoneksi." },
  { "en": "Apa Itu Chemical-Mechanical Planarization (CMP)?", "id": "Proses Untuk Meratakan Permukaan." },
  { "en": "Apa Itu Desain Hierarkis?", "id": "Membagi Desain Menjadi Modul-modul." },
  { "en": "Apa Itu Sel?", "id": "Blok Bangunan Dasar Dalam Desain." },
  { "en": "Apa Itu Floorplanning?", "id": "Menentukan Penempatan Blok-blok Utama." },
  { "en": "Apa Itu Desain Power Grid?", "id": "Merancang Jaringan Distribusi Daya." },
  { "en": "Apa Itu IR Drop?", "id": "Penurunan Tegangan Akibat Resistansi." },
  { "en": "Apa Itu Verifikasi Fisik?", "id": "Memeriksa Tata Letak Terhadap Aturan." },
  { "en": "Apa Itu Antena Diode?", "id": "Dioda Untuk Melindungi Dari Efek Antena." },
  { "en": "Apa Itu Yield?", "id": "Persentase Chip Yang Berfungsi." },
  { "en": "Apa Itu Binning?", "id": "Mengklasifikasikan Chip Berdasarkan Kinerja." },
  { "en": "Apa Itu Pengujian Wafer?", "id": "Pengujian Yang Dilakukan Pada Wafer." },
  { "en": "Apa Itu Dicing?", "id": "Memotong Wafer Menjadi Chip." },
  { "en": "Apa Itu Packaging?", "id": "Melindungi Chip Dan Menyediakan Koneksi." },
  { "en": "Apa Itu Lead Frame?", "id": "Struktur Logam Dalam Paket IC." },
  { "en": "Apa Itu Ball Grid Array (BGA)?", "id": "Jenis Paket Dengan Bola Solder." },
  { "en": "Apa Itu System-in-Package (SiP)?", "id": "Beberapa Chip Dalam Satu Paket." },
  { "en": "Apa Itu 3D Integrated Circuit?", "id": "Menumpuk Chip Secara Vertikal." },
  { "en": "Apa Itu Through-Silicon Via (TSV)?", "id": "Koneksi Vertikal Melalui Chip." },
  { "en": "Apa Itu Interposer?", "id": "Lapisan Menengah Untuk Menghubungkan Chip." },
  { "en": "Apa Itu High Bandwidth Memory (HBM)?", "id": "Memori Yang Ditumpuk Secara 3D." },
  { "en": "Apa Itu Logika Pre-Charge/Evaluate?", "id": "Teknik Logika Dinamis." },
  { "en": "Apa Itu Logika Zipper?", "id": "Jenis Logika Dinamis Lainnya." },
  { "en": "Apa Itu Logika NORA?", "id": "No-Race Logic." },
  { "en": "Apa Itu Penundaan Fasa?", "id": "Ukuran Keterlambatan Relatif." },
  { "en": "Apa Itu Penundaan Grup?", "id": "Ukuran Keterlambatan Untuk Amplitudo." },
  { "en": "Apa Itu Distorsi Fasa?", "id": "Penundaan Fasa Yang Tidak Linier." },
  { "en": "Apa Itu Konversi Analog-ke-Digital?", "id": "Nama Lain Untuk ADC." },
  { "en": "Apa Itu Konversi Digital-ke-Analog?", "id": "Nama Lain Untuk DAC." },
  { "en": "Apa Itu Teori Sampling?", "id": "Dasar Untuk Konversi Sinyal." },
  { "en": "Apa Itu Sinyal Waktu Kontinu?", "id": "Sinyal Yang Didefinisikan Untuk Semua." },
  { "en": "Apa Itu Sinyal Waktu Diskrit?", "id": "Sinyal Yang Didefinisikan Pada Waktu." },
  { "en": "Apa Itu Kuantisasi?", "id": "Merepresentasikan Nilai Dengan Himpunan." },
  { "en": "Apa Itu Derau Kuantisasi?", "id": "Kesalahan Yang Diperkenalkan Oleh Kuantisasi." },
  { "en": "Apa Itu Dithering?", "id": "Menambahkan Derau Untuk Mengurangi Distorsi." },
  { "en": "Apa Itu Noise Shaping?", "id": "Memindahkan Derau Kuantisasi Ke Frekuensi Lain." },
  { "en": "Apa Itu Sigma-Delta Modulator?", "id": "Digunakan Dalam ADC Dan DAC Resolusi Tinggi." },
  { "en": "Apa Itu Oversampling?", "id": "Mengambil Sampel Jauh Di Atas Laju Nyquist." },
  { "en": "Apa Itu Desimasi?", "id": "Mengurangi Laju Sampling Sinyal Digital." },
  { "en": "Apa Itu Interpolasi?", "id": "Meningkatkan Laju Sampling Sinyal Digital." },
  { "en": "Apa Itu Register File?", "id": "Array Register Berkecepatan Tinggi." },
  { "en": "Apa Itu Port Baca?", "id": "Port Untuk Membaca Data Dari Register File." },
  { "en": "Apa Itu Port Tulis?", "id": "Port Untuk Menulis Data Ke Register File." },
  { "en": "Apa Itu Multi-Ported Memory?", "id": "Memori Dengan Beberapa Port Baca/Tulis." },
  { "en": "Apa Itu Algoritma Booth?", "id": "Algoritma Untuk Perkalian Biner Bertanda." },
  { "en": "Apa Itu Wallace Tree?", "id": "Struktur Pengganda Kombinasional Cepat." },
  { "en": "Apa Itu CORDIC (Coordinate Rotation Digital Computer)?", "id": "Algoritma Untuk Menghitung Fungsi Trigonometri." },
  { "en": "Apa Itu Representasi Titik Tetap (Fixed-Point)?", "id": "Merepresentasikan Bilangan Pecahan Dengan Skala Tetap." },
  { "en": "Apa Itu Format Q?", "id": "Notasi Untuk Representasi Titik Tetap." },
  { "en": "Apa Itu Logika Ternary?", "id": "Logika Yang Menggunakan Tiga Nilai." },
  { "en": "Apa Tiga Nilai Dalam Logika Ternary?", "id": "Benar, Salah, Dan Tidak Diketahui." },
  { "en": "Apa Itu Logika Multi-Nilai?", "id": "Logika Dengan Lebih Dari Dua Nilai." },
  { "en": "Apa Itu Pemrosesan Sinyal Digital (DSP)?", "id": "Memproses Sinyal Dalam Domain Digital." },
  { "en": "Apa Itu MAC (Multiply-Accumulate) Unit?", "id": "Operasi Fundamental Dalam DSP." },
  { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Digital Tanpa Umpan Balik." },
  { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Digital Dengan Umpan Balik." },
  { "en": "Apa Itu Konvolusi?", "id": "Operasi Matematis Untuk Mengimplementasikan Filter." },
  { "en": "Apa Itu Fast Fourier Transform (FFT)?", "id": "Algoritma Cepat Untuk Analisis Spektrum." },
  { "en": "Apa Itu Butterfly Operation?", "id": "Operasi Dasar Dalam Algoritma FFT." },
  { "en": "Apa Itu Desain Tahan Kesalahan?", "id": "Desain Yang Dapat Beroperasi." },
  { "en": "Apa Itu Mode Kegagalan?", "id": "Cara Komponen Gagal." },
  { "en": "Apa Itu Redundansi Spasial?", "id": "Menggunakan Komponen Perangkat Keras Ekstra." },
  { "en": "Apa Itu Redundansi Temporal?", "id": "Mengulangi Operasi Dalam Waktu." },
  { "en": "Apa Itu Redundansi Informasi?", "id": "Menggunakan Kode Koreksi Kesalahan." },
  { "en": "Apa Itu Triple Modular Redundancy (TMR)?", "id": "Menggunakan Tiga Modul Dan Pemilih Mayoritas." },
  { "en": "Apa Itu Pemilih Mayoritas (Majority Voter)?", "id": "Memilih Output Yang Paling Umum." },
  { "en": "Apa Itu N-Modular Redundancy?", "id": "Generalisasi Dari TMR." },
  { "en": "Apa Itu Standby Sparing?", "id": "Menggunakan Komponen Cadangan." },
  { "en": "Apa Itu Hot Standby?", "id": "Cadangan Ditenagai Dan Siap." },
  { "en": "Apa Itu Cold Standby?", "id": "Cadangan Tidak Ditenagai Sampai Dibutuhkan." },
  { "en": "Apa Itu Graceful Degradation?", "id": "Penurunan Kinerja Secara Bertahap." },
  { "en": "Apa Itu Fail-Safe?", "id": "Sistem Gagal Dalam Keadaan Aman." },
  { "en": "Apa Itu Fail-Operational?", "id": "Sistem Terus Beroperasi Setelah Gagal." },
  { "en": "Apa Itu Sirkuit Logika Reversibel?", "id": "Input Dapat Dipulihkan Dari Output." },
  { "en": "Mengapa Logika Reversibel Penting?", "id": "Untuk Komputasi Kuantum Dan Daya Rendah." },
  { "en": "Apa Itu Gerbang Toffoli?", "id": "Gerbang Tiga-Input Reversibel Universal." },
  { "en": "Apa Itu Gerbang Fredkin?", "id": "Gerbang Tiga-Input Reversibel Lainnya." },
  { "en": "Apa Itu Garbage Bit?", "id": "Output Tambahan Dalam Logika Reversibel." },
  { "en": "Apa Itu Prinsip Landauer?", "id": "Batas Energi Minimum Untuk Menghapus." },
  { "en": "Apa Itu Desain Berbasis Clock?", "id": "Nama Lain Untuk Desain Sinkron." },
  { "en": "Apa Itu Desain Berbasis Peristiwa?", "id": "Nama Lain Untuk Desain Asinkron." },
  { "en": "Apa Itu Global Asynchronous, Locally Synchronous (GALS)?", "id": "Pendekatan Desain Hibrida." },
  { "en": "Apa Itu Komunikasi Optik?", "id": "Menggunakan Cahaya Untuk Transmisi Data." },
  { "en": "Apa Itu Fotonika?", "id": "Ilmu Cahaya." },
  { "en": "Apa Itu Serat Optik?", "id": "Pandu Gelombang Untuk Cahaya." },
  { "en": "Apa Itu Optoelektronika?", "id": "Perangkat Yang Mengubah Listrik." },
  { "en": "Apa Itu Verifikasi Hierarkis?", "id": "Memverifikasi Desain Pada Level Berbeda." },
  { "en": "Apa Itu Simulasi Akselerasi Perangkat Keras?", "id": "Menggunakan Perangkat Keras Khusus." },
  { "en": "Apa Itu Emulasi?", "id": "Mensimulasikan Sistem Menggunakan Perangkat Keras." },
  { "en": "Apa Itu Prototyping FPGA?", "id": "Mengimplementasikan Desain ASIC Di FPGA." },
  { "en": "Apa Itu Linting Kode?", "id": "Analisis Statis Kode Sumber." },
  { "en": "Apa Itu Cross-Domain Clock (CDC) Analysis?", "id": "Verifikasi Statis Untuk Desain Multi-Clock." },
  { "en": "Apa Itu Pengoptimalan Retiming?", "id": "Memindahkan Register Untuk Meningkatkan Clock." },
  { "en": "Apa Itu Pemipaan (Pipelining) Otomatis?", "id": "Alat Sintesis Menambahkan Tahapan Pipeline." },
  { "en": "Apa Itu Resource Sharing?", "id": "Menggunakan Satu Komponen Untuk Beberapa." },
  { "en": "Apa Itu Chaining?", "id": "Menghubungkan Operasi Kombinasional." },
  { "en": "Apa Itu Pustaka Sel Standar?", "id": "Kumpulan Gerbang Logika Pra-desain." },
  { "en": "Apa Itu Karakterisasi Pustaka?", "id": "Mengukur Kinerja Sel." },
  { "en": "Apa Itu Model Waktu Non-Linier?", "id": "Model Penundaan Akurat Untuk Sel." },
  { "en": "Apa Itu On-Chip Variation (OCV)?", "id": "Variasi Kinerja Di Dalam Chip." },
  { "en": "Apa Itu Analisis Waktu Statistik?", "id": "Memperhitungkan Variasi Proses." },
  { "en": "Apa Itu Monte Carlo Simulation?", "id": "Simulasi Menggunakan Angka Acak." },
  { "en": "Apa Itu Jitter Deterministik?", "id": "Jitter Yang Dapat Diprediksi." },
  { "en": "Apa Itu Jitter Acak?", "id": "Jitter Yang Tidak Dapat Diprediksi." },
  { "en": "Apa Itu Total Jitter?", "id": "Kombinasi Jitter Deterministik Dan Acak." },
  { "en": "Apa Itu Phase-Locked Loop (PLL)?", "id": "Sirkuit Untuk Menghasilkan Sinyal Clock." },
  { "en": "Apa Itu Delay-Locked Loop (DLL)?", "id": "Sirkuit Untuk Menyelaraskan Sinyal Clock." },
  { "en": "Apa Itu Clock Tree Synthesis (CTS)?", "id": "Membangun Jaringan Distribusi Clock." },
  { "en": "Apa Itu Clock Buffer?", "id": "Buffer Khusus Untuk Menggerakkan Sinyal." },
  { "en": "Apa Itu Skew Niat (Intentional Skew)?", "id": "Sengaja Memperkenalkan Skew Untuk Waktu." },
  { "en": "Apa Itu Desain Berbasis Platform?", "id": "Mendesain Menggunakan Platform Yang Dapat." },
  { "en": "Apa Itu Kekayaan Intelektual (IP)?", "id": "Blok Desain Yang Dapat Dilisensikan." },
  { "en": "Apa Itu Sintesis Tingkat Tinggi (HLS)?", "id": "Membuat HDL Dari Bahasa." },
  { "en": "Bahasa Apa Yang Digunakan Untuk HLS?", "id": "C, C++, SystemC." },
  { "en": "Apa Itu Penjadwalan?", "id": "Menugaskan Operasi Ke Siklus Clock." },
  { "en": "Apa Itu Alokasi?", "id": "Menugaskan Operasi Ke Unit Fungsional." },
  { "en": "Apa Itu Binding?", "id": "Memetakan Variabel Ke Register." },
  { "en": "Apa Itu Electronic System-Level (ESL) Design?", "id": "Desain Pada Tingkat Abstraksi Tinggi." },
  { "en": "Apa Itu Transaction-Level Modeling (TLM)?", "id": "Pemodelan Komunikasi Berbasis Transaksi." },
  { "en": "Apa Itu SystemC?", "id": "Pustaka C++ Untuk Pemodelan Sistem." },
  { "en": "Apa Itu Co-simulation?", "id": "Menjalankan Simulator Berbeda Secara Bersamaan." },
  { "en": "Apa Itu Hardware/Software Co-design?", "id": "Mendesain Perangkat Keras Dan Lunak." },
  { "en": "Apa Itu Partisi?", "id": "Memutuskan Fungsi Mana Yang Ditempatkan." },
  { "en": "Apa Itu Antarmuka Perangkat Lunak?", "id": "Cara Perangkat Lunak Berinteraksi." },
  { "en": "Apa Itu Antarmuka Perangkat Keras?", "id": "Cara Perangkat Keras Berinteraksi." },
  { "en": "Apa Itu Abstraksi?", "id": "Menyembunyikan Detail Implementasi." },
  { "en": "Apa Itu Refinement?", "id": "Proses Menambahkan Detail." },
  { "en": "Apa Itu Model Eksekusi?", "id": "Bagaimana Program Dieksekusi." },
  { "en": "Apa Itu Verifikasi Sistem?", "id": "Memverifikasi Sistem Secara Keseluruhan." },
  { "en": "Apa Itu Integrasi Sistem?", "id": "Menggabungkan Komponen Menjadi Sistem." },
  { "en": "Apa Itu Pengujian Sistem?", "id": "Menguji Sistem Yang Terintegrasi." },
  { "en": "Apa Itu Debugging?", "id": "Proses Menemukan Dan Memperbaiki Kesalahan." },
  { "en": "Apa Itu Trace?", "id": "Catatan Peristiwa Eksekusi." },
  { "en": "Apa Itu Breakpoint?", "id": "Titik Henti Dalam Program." },
  { "en": "Apa Itu Single-Stepping?", "id": "Mengeksekusi Kode Baris Demi Baris." },
  { "en": "Apa Itu Profiler?", "id": "Alat Untuk Menganalisis Kinerja." },
  { "en": "Apa Itu Hotspot?", "id": "Bagian Kode Yang Paling Sering." },
  { "en": "Apa Itu Analisis Fungsional?", "id": "Memverifikasi Logika Tanpa Memperhatikan Waktu." },
  { "en": "Apa Itu Logika Kombinatorial Asinkron?", "id": "Sirkuit Kombinasional Dengan Umpan Balik." },
  { "en": "Apa Itu Osilator Cincin?", "id": "Rantai Ganjil Inverter Dalam Lingkaran." },
  { "en": "Apa Kegunaan Osilator Cincin?", "id": "Menghasilkan Clock Atau Mengukur Penundaan." },
  { "en": "Apa Itu Arbiter?", "id": "Sirkuit Untuk Memberikan Akses Sumber Daya." },
  { "en": "Apa Masalah Dalam Desain Arbiter?", "id": "Metastabilitas Saat Permintaan Simultan." },
  { "en": "Apa Itu Elemen Muller C?", "id": "Gerbang Logika Untuk Sirkuit Asinkron." },
  { "en": "Kapan Output Elemen C Berubah?", "id": "Saat Semua Inputnya Sama." },
  { "en": "Apa Itu Desain Delay-Insensitive?", "id": "Sirkuit Asinkron Yang Benar." },
  { "en": "Apa Itu Desain Quasi-Delay-Insensitive (QDI)?", "id": "Bentuk Desain Asinkron Yang Praktis." },
  { "en": "Apa Itu Carry-Save Adder?", "id": "Penjumlah Yang Menunda Propagasi Carry." },
  { "en": "Apa Itu Carry-Select Adder?", "id": "Menghitung Hasil Penjumlahan Secara Paralel." },
  { "en": "Apa Itu Carry-Skip Adder?", "id": "Mempercepat Propagasi Carry." },
  { "en": "Apa Itu Prefix Adder?", "id": "Kelas Penjumlah Cepat (Contoh: Kogge-Stone)." },
  { "en": "Apa Itu Kogge-Stone Adder?", "id": "Jenis Penjumlah Awalan Paralel." },
  { "en": "Apa Itu Algoritma Perkalian Booth?", "id": "Mengurangi Jumlah Penjumlahan Parsial." },
  { "en": "Apa Itu Wallace Tree Multiplier?", "id": "Menggunakan Carry-Save Adder Untuk Menjumlahkan." },
  { "en": "Apa Itu Dadda Multiplier?", "id": "Pengganda Yang Mirip Dengan Wallace." },
  { "en": "Apa Itu Signed Magnitude Representation?", "id": "Satu Bit Untuk Tanda, Sisanya Besaran." },
  { "en": "Apa Masalah Signed Magnitude?", "id": "Memiliki Dua Representasi Untuk Nol." },
  { "en": "Apa Itu One's Complement?", "id": "Membalikkan Semua Bit Untuk Negasi." },
  { "en": "Apa Masalah One's Complement?", "id": "Juga Memiliki Dua Representasi Nol." },
  { "en": "Apa Itu Representasi Bias (Excess-K)?", "id": "Menambahkan Bias Ke Nilai Sebenarnya." },
  { "en": "Di Mana Representasi Bias Digunakan?", "id": "Untuk Eksponen Dalam Bilangan Floating-Point." },
  { "en": "Apa Itu Rounding Modes?", "id": "Aturan Untuk Pembulatan Aritmetika." },
  { "en": "Apa Itu Round-to-Nearest?", "id": "Membulatkan Ke Nilai Terdekat." },
  { "en": "Apa Itu Round-Toward-Zero?", "id": "Membulatkan Menuju Arah Nol." },
  { "en": "Apa Itu Round-Toward-Infinity?", "id": "Membulatkan Menuju Tak Terhingga Positif/Negatif." },
  { "en": "Apa Itu Satuan Logika Dapat Diprogram (PLD)?", "id": "Nama Lain Untuk Programmable Logic Device." },
  { "en": "Apa Itu Generic Array Logic (GAL)?", "id": "Jenis PAL Dengan Makrosel Output." },
  { "en": "Apa Itu Makrosel?", "id": "Blok Logika Output Yang Dapat Diprogram." },
  { "en": "Apa Isi Makrosel?", "id": "Flip-Flop, Multiplexer, Dan Logika." },
  { "en": "Apa Itu Interkoneksi Dapat Diprogram?", "id": "Matriks Saklar Untuk Menghubungkan Blok." },
  { "en": "Apa Itu Bit Konfigurasi?", "id": "Bit Yang Menyimpan Konfigurasi PLD." },
  { "en": "Apa Itu Peta Jalan (Roadmap) Teknologi?", "id": "Rencana Untuk Evolusi Teknologi Masa Depan." },
  { "en": "Apa Itu International Technology Roadmap for Semiconductors (ITRS)?", "id": "Dokumen Prediksi Untuk Industri Semikonduktor." },
  { "en": "Apa Itu Transistor Terowongan (Tunnel FET)?", "id": "Jenis Transistor Hemat Daya." },
  { "en": "Apa Itu Spin-Transfer Torque (STT-RAM)?", "id": "Jenis Memori Magnetik (MRAM)." },
  { "en": "Apa Itu Memristor?", "id": "Elemen Sirkuit Pasif Keempat." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Meniru Arsitektur Otak." },
  { "en": "Apa Itu Komputasi In-Memory?", "id": "Melakukan Komputasi Di Dalam Unit Memori." },
  { "en": "Apa Itu Content-Addressable Memory (CAM)?", "id": "Memori Yang Dicari Berdasarkan Konten." },
  { "en": "Apa Itu Ternary CAM (TCAM)?", "id": "CAM Yang Dapat Menyimpan Don't Care." },
  { "en": "Di Mana TCAM Digunakan?", "id": "Dalam Peralatan Jaringan Untuk Pencarian." },
  { "en": "Apa Itu Bus Tightly Coupled?", "id": "Bus Dengan Interaksi Cepat Antar Komponen." },
  { "en": "Apa Itu Bus Loosely Coupled?", "id": "Komponen Bekerja Lebih Independen." },
  { "en": "Apa Itu Protokol Bus?", "id": "Aturan Komunikasi Di Atas Bus." },
  { "en": "Apa Itu Transaksi Bus?", "id": "Satu Operasi Lengkap Di Bus." },
  { "en": "Apa Itu Fase Alamat?", "id": "Fase Transaksi Dimana Alamat Dikirim." },
  { "en": "Apa Itu Fase Data?", "id": "Fase Transaksi Dimana Data Ditransfer." },
  { "en": "Apa Itu Transaksi Terpisah (Split Transaction)?", "id": "Memisahkan Fase Permintaan Dan Respons." },
  { "en": "Apa Itu Burst Transfer?", "id": "Mentransfer Beberapa Data Dalam Satu Transaksi." },
  { "en": "Apa Itu Cache Coherency?", "id": "Menjaga Konsistensi Data Antar Cache." },
  { "en": "Apa Itu Protokol Snooping?", "id": "Cache Memantau Bus Untuk Aktivitas." },
  { "en": "Apa Itu Protokol Berbasis Direktori?", "id": "Direktori Terpusat Melacak Status." },
  { "en": "Apa Itu MESI (Modified, Exclusive, Shared, Invalid)?", "id": "Protokol Koherensi Cache." },
  { "en": "Apa Itu Pin Snooping?", "id": "Sistem Memantau Pin Prosesor." },
  { "en": "Apa Itu False Sharing?", "id": "Dua Prosesor Berbagi Blok Cache." },
  { "en": "Apa Itu Synchronization Primitive?", "id": "Operasi Tingkat Rendah Untuk Sinkronisasi." },
  { "en": "Apa Itu Test-and-Set?", "id": "Instruksi Atomik Untuk Kunci." },
  { "en": "Apa Itu Compare-and-Swap (CAS)?", "id": "Instruksi Atomik Lainnya." },
  { "en": "Apa Itu Load-Link/Store-Conditional?", "id": "Pasangan Instruksi Atomik." },
  { "en": "Apa Itu Memory Barrier (Fence)?", "id": "Instruksi Untuk Menegakkan Urutan Memori." },
  { "en": "Apa Itu Model Konsistensi?", "id": "Aturan Tentang Bagaimana Operasi Terlihat." },
  { "en": "Apa Itu Konsistensi Sekuensial?", "id": "Model Konsistensi Paling Ketat." },
  { "en": "Apa Itu Konsistensi Longgar (Relaxed)?", "id": "Mengizinkan Pengurutan Ulang Operasi." },
  { "en": "Apa Itu Logika Temporal?", "id": "Logika Untuk Bernalar Tentang Waktu." },
  { "en": "Apa Itu Linear Temporal Logic (LTL)?", "id": "Jenis Logika Temporal." },
  { "en": "Apa Itu Computation Tree Logic (CTL)?", "id": "Jenis Logika Temporal Percabangan." },
  { "en": "Apa Itu Binary Decision Diagram (BDD)?", "id": "Representasi Grafis Dari Fungsi Boolean." },
  { "en": "Apa Keuntungan BDD?", "id": "Dapat Merepresentasikan Fungsi Secara Ringkas." },
  { "en": "Apa Itu Satisfiability (SAT) Solver?", "id": "Algoritma Untuk Memecahkan Masalah SAT." },
  { "en": "Apa Itu Boolean Satisfiability Problem (SAT)?", "id": "Menentukan Apakah Formula Dapat Dipenuhi." },
  { "en": "Apa Itu Desain Tahan Variasi?", "id": "Desain Yang Tahan Terhadap Variasi Proses." },
  { "en": "Apa Itu Variasi Proses?", "id": "Perbedaan Kecil Selama Manufaktur." },
  { "en": "Apa Itu Analisis Pojok (Corner)?", "id": "Simulasi Pada Kondisi Proses Ekstrem." },
  { "en": "Apa Itu Pojok FF (Fast-Fast)?", "id": "Transistor NMOS Dan PMOS Cepat." },
  { "en": "Apa Itu Pojok SS (Slow-Slow)?", "id": "Transistor NMOS Dan PMOS Lambat." },
  { "en": "Apa Itu Pemodelan Waktu Statistik?", "id": "Memodelkan Penundaan Sebagai Distribusi." },
  { "en": "Apa Itu On-Chip Variation (OCV)?", "id": "Variasi Kinerja Di Dalam Satu Chip." },
  { "en": "Apa Itu Desain Berbasis Platform?", "id": "Mendesain Untuk Arsitektur Platform." },
  { "en": "Apa Itu Sistem Operasi Real-Time (RTOS)?", "id": "OS Dengan Jaminan Waktu." },
  { "en": "Apa Itu Hard Real-Time?", "id": "Tenggat Waktu Tidak Boleh Terlewat." },
  { "en": "Apa Itu Soft Real-Time?", "id": "Tenggat Waktu Boleh Terlewat Sesekali." },
  { "en": "Apa Itu Penjadwalan Prioritas?", "id": "Tugas Prioritas Tinggi Dijalankan Dahulu." },
  { "en": "Apa Itu Rate-Monotonic Scheduling (RMS)?", "id": "Algoritma Penjadwalan Prioritas Statis." },
  { "en": "Apa Itu Earliest Deadline First (EDF)?", "id": "Algoritma Penjadwalan Prioritas Dinamis." },
  { "en": "Apa Itu Priority Inversion?", "id": "Tugas Prioritas Tinggi Diblokir." },
  { "en": "Apa Itu Priority Inheritance Protocol?", "id": "Solusi Untuk Priority Inversion." },
  { "en": "Apa Itu Interrupt Latency?", "id": "Waktu Tunda Untuk Menangani Interupsi." },
  { "en": "Apa Itu Kernel Preemption?", "id": "Kernel Dapat Diinterupsi." },
  { "en": "Apa Itu Sistem Terdistribusi?", "id": "Beberapa Komputer Bekerja Sama." },
  { "en": "Apa Itu Komunikasi Antar-Proses (IPC)?", "id": "Mekanisme Komunikasi Antar Proses." },
  { "en": "Apa Itu Socket?", "id": "Titik Akhir Untuk Komunikasi." },
  { "en": "Apa Itu Remote Procedure Call (RPC)?", "id": "Memanggil Prosedur Di Mesin Lain." },
  { "en": "Apa Itu Message Queue?", "id": "Antrian Pesan Untuk Komunikasi." },
  { "en": "Apa Itu Shared Memory?", "id": "Memori Yang Dibagi Antar Proses." },
  { "en": "Apa Itu Sinkronisasi?", "id": "Mengkoordinasikan Eksekusi Proses." },
  { "en": "Apa Itu Mutex (Mutual Exclusion)?", "id": "Primitif Sinkronisasi Untuk Mencegah." },
  { "en": "Apa Itu Semaphore?", "id": "Variabel Sinkronisasi." },
  { "en": "Apa Itu Operasi P (Wait)?", "id": "Menurunkan Nilai Semaphore." },
  { "en": "Apa Itu Operasi V (Signal)?", "id": "Menaikkan Nilai Semaphore." },
  { "en": "Apa Itu Deadlock?", "id": "Proses Saling Menunggu." },
  { "en": "Apa Empat Kondisi Deadlock?", "id": "Mutual Exclusion, Hold and Wait, No Preemption." },
  { "en": "Apa Itu Pencegahan Deadlock?", "id": "Mencegah Salah Satu Kondisi." },
  { "en": "Apa Itu Penghindaran Deadlock?", "id": "Menghindari Masuk Ke Keadaan." },
  { "en": "Apa Itu Algoritma Banker?", "id": "Algoritma Penghindaran Deadlock." },
  { "en": "Apa Itu Deteksi Deadlock?", "id": "Mendeteksi Jika Deadlock Telah Terjadi." },
  { "en": "Apa Itu Pemulihan Deadlock?", "id": "Memulihkan Sistem Dari Deadlock." },
  { "en": "Apa Itu Graf Alokasi Sumber Daya?", "id": "Graf Untuk Memodelkan Alokasi." },
  { "en": "Apa Itu Gerbang NOT CMOS?", "id": "Terdiri Dari Satu PMOS Dan Satu NMOS." },
  { "en": "Apa Itu Gerbang NAND CMOS?", "id": "PMOS Paralel, NMOS Seri." },
  { "en": "Apa Itu Gerbang NOR CMOS?", "id": "PMOS Seri, NMOS Paralel." },
  { "en": "Apa Itu Logika Pass-Transistor?", "id": "Menggunakan Transistor Sebagai Saklar." },
  { "en": "Apa Kelemahan Logika Pass-Transistor?", "id": "Degradasi Level Tegangan." },
  { "en": "Apa Itu Restorasi Level?", "id": "Memulihkan Level Tegangan Penuh." },
  { "en": "Apa Itu Gerbang Transmisi?", "id": "Saklar CMOS Dua Arah." },
  { "en": "Apa Itu Logika Dinamis?", "id": "Menggunakan Kapasitansi Untuk Menyimpan." },
  { "en": "Apa Itu Fase Precharge?", "id": "Mengisi Kapasitor Output." },
  { "en": "Apa Itu Fase Evaluate?", "id": "Output Ditarik Turun." },
  { "en": "Apa Itu Logika Domino?", "id": "Kaskade Gerbang Dinamis." },
  { "en": "Apa Itu Kaki (Foot) Clock?", "id": "Transistor Ekstra Untuk Mencegah." },
  { "en": "Apa Itu Cascading?", "id": "Menghubungkan Output Satu Gerbang." },
  { "en": "Apa Itu Fan-in?", "id": "Jumlah Input Gerbang." },
  { "en": "Apa Itu Fan-out?", "id": "Jumlah Gerbang Yang Digerakkan." },
  { "en": "Apa Itu Penundaan Propagasi?", "id": "Waktu Antara Perubahan Input Dan Output." },
  { "en": "Apa Itu tPLH?", "id": "Penundaan Dari Rendah Ke Tinggi." },
  { "en": "Apa Itu tPHL?", "id": "Penundaan Dari Tinggi Ke Rendah." },
  { "en": "Apa Itu Model Penundaan Kawat?", "id": "Model Matematis Untuk Penundaan." },
  { "en": "Apa Itu Model Elmore Delay?", "id": "Model RC Untuk Keterlambatan." },
  { "en": "Apa Itu Buffer Inverting?", "id": "Terdiri Dari Dua Inverter." },
  { "en": "Apa Itu Buffer Non-inverting?", "id": "Terdiri Dari Satu Inverter." },
  { "en": "Apa Itu Penyisipan Buffer?", "id": "Menambahkan Buffer Untuk Mengurangi." },
  { "en": "Apa Itu Desain Logika Kustom?", "id": "Setiap Transistor Didesain Manual." },
  { "en": "Apa Itu Desain Sel Standar?", "id": "Menggunakan Pustaka Sel Pra-desain." },
  { "en": "Apa Itu Pustaka Sel?", "id": "Kumpulan Gerbang Logika." },
  { "en": "Apa Itu Karakterisasi Sel?", "id": "Mengukur Kinerja Sel." },
  { "en": "Apa Itu Data Sheet?", "id": "Dokumen Spesifikasi Komponen." },
  { "en": "Apa Itu Batas Operasi?", "id": "Kondisi Maksimum Dan Minimum." },
  { "en": "Apa Itu Suhu Simpang (Junction Temperature)?", "id": "Suhu Internal Semikonduktor." },
  { "en": "Apa Itu Resistansi Termal?", "id": "Hambatan Aliran Panas." },
  { "en": "Apa Itu Pendingin (Heatsink)?", "id": "Menghilangkan Panas Dari Komponen." },
  { "en": "Apa Itu Pengujian Fungsional?", "id": "Memverifikasi Fungsi Logika." },
  { "en": "Apa Itu Pengujian Struktural?", "id": "Memverifikasi Struktur Fisik." },
  { "en": "Apa Itu Vektor Uji?", "id": "Pola Input/Output Untuk Pengujian." },
  { "en": "Apa Itu Observabilitas?", "id": "Kemudahan Mengamati Nilai." },
  { "en": "Apa Itu Kontrolabilitas?", "id": "Kemudahan Mengatur Nilai." },
  { "en": "Apa Itu Pengujian Ad-hoc?", "id": "Teknik Pengujian Informal." },
  { "en": "Apa Itu Titik Uji?", "id": "Titik Akses Untuk Pengujian." },
  { "en": "Apa Itu Kompresi Uji?", "id": "Mengurangi Volume Data Uji." },
  { "en": "Apa Itu Signature Analysis?", "id": "Mengompresi Respons Uji." },
  { "en": "Apa Itu MISR (Multiple-Input Signature Register)?", "id": "Register Untuk Analisis Tanda Tangan." },
  { "en": "Apa Itu LFSR (Linear-Feedback Shift Register)?", "id": "Penghasil Pola Uji." },
  { "en": "Apa Itu IDDQ Testing?", "id": "Mengukur Arus Diam." },
  { "en": "Untuk Apa IDDQ Testing?", "id": "Mendeteksi Cacat Jembatan." },
  { "en": "Apa Itu Pengujian Tunda?", "id": "Mendeteksi Cacat Yang Mempengaruhi." },
  { "en": "Apa Itu Model Kesalahan Transisi?", "id": "Model Untuk Cacat Tunda." },
  { "en": "Apa Itu Path Delay Test?", "id": "Menguji Penundaan Sepanjang Jalur." },
  { "en": "Apa Itu Pengujian Sistem-on-Chip (SoC)?", "id": "Tantangan Menguji Chip Kompleks." },
  { "en": "Apa Itu Test Wrapper?", "id": "Logika Untuk Mengisolasi Dan Menguji." },
  { "en": "Apa Itu Test Access Mechanism (TAM)?", "id": "Mekanisme Untuk Mengakses Core." },
  { "en": "Apa Itu Standar IEEE 1500?", "id": "Standar Untuk Pengujian Core." },
  { "en": "Apa Itu Pengujian Analog?", "id": "Menguji Sirkuit Analog." },
  { "en": "Apa Itu Pengujian Sinyal Campuran?", "id": "Menguji Sirkuit Dengan Bagian." },
  { "en": "Apa Itu Loopback Test?", "id": "Output Dihubungkan Kembali Ke Input." },
  { "en": "Apa Itu Diagnosis Kesalahan?", "id": "Menentukan Lokasi Dan Sifat." },
  { "en": "Apa Itu Kamus Kesalahan?", "id": "Database Tanda Tangan Kesalahan." },
  { "en": "Apa Itu Simulasi Kesalahan?", "id": "Mensimulasikan Sirkuit Dengan Kesalahan." },
  { "en": "Apa Itu Parallel Fault Simulation?", "id": "Mensimulasikan Banyak Kesalahan." },
  { "en": "Apa Itu Deductive Fault Simulation?", "id": "Menyimpulkan Kesalahan Yang Terdeteksi." },
  { "en": "Apa Itu Concurrent Fault Simulation?", "id": "Mensimulasikan Sirkuit Baik." },
  { "en": "Apa Itu Desain Logika Asinkron?", "id": "Sirkuit Tanpa Sinyal Clock." },
  { "en": "Apa Itu Sirkuit Self-Timed?", "id": "Sirkuit Asinkron." },
  { "en": "Apa Itu Micropipeline?", "id": "Pipeline Asinkron." },
  { "en": "Apa Itu Bundled Data?", "id": "Data Dikirim Dengan Sinyal." },
  { "en": "Apa Itu Encoding Dual-Rail?", "id": "Menggunakan Dua Kawat." },
  { "en": "Apa Itu Indikasi Penyelesaian?", "id": "Sinyal Yang Menunjukkan Operasi." },
  { "en": "Apa Itu Desain Delay-Insensitive?", "id": "Operasi Benar Terlepas Dari." },
  { "en": "Apa Itu Desain Quasi-Delay-Insensitive?", "id": "Bentuk Desain Asinkron." },
  { "en": "Apa Itu Elemen Muller C?", "id": "Gerbang Untuk Sinkronisasi." },
  { "en": "Apa Itu Arbiter?", "id": "Sirkuit Untuk Memberikan Akses." },
  { "en": "Apa Itu Metastabilitas Arbiter?", "id": "Dapat Masuk Ke Keadaan." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures) Metastabilitas?", "id": "Waktu Rata-rata Antara Kegagalan." },
  { "en": "Apa Itu Synchronizer?", "id": "Sirkuit Untuk Transfer Data." },
  { "en": "Apa Itu Clock Domain?", "id": "Bagian Sirkuit Dengan Clock." },
  { "en": "Apa Itu Clock Domain Crossing?", "id": "Transfer Antara Domain Clock." },
  { "en": "Apa Itu Two-Flip-Flop Synchronizer?", "id": "Sinkronisasi Paling Dasar." },
  { "en": "Apa Itu FIFO (First-In, First-Out) Asinkron?", "id": "Buffer Untuk Transfer Antar Clock." },
  { "en": "Apa Itu Pointer Gray Code?", "id": "Mencegah Kesalahan Saat Membaca." },
  { "en": "Apa Itu Sinyal Lebar Pulsa?", "id": "Sinyal Yang Aktif Untuk Satu." },
  { "en": "Apa Itu Sinyal Toggle?", "id": "Sinyal Yang Berubah Setiap Kali." },
  { "en": "Apa Itu Handshake?", "id": "Protokol Permintaan/Pengakuan." },
  { "en": "Apa Itu Handshake Dua Fase?", "id": "Menggunakan Transisi Sinyal." },
  { "en": "Apa Itu Handshake Empat Fase?", "id": "Menggunakan Level Sinyal." },
  { "en": "Apa Itu Detektor Tepi?", "id": "Menghasilkan Pulsa Pada Tepi." },
  { "en": "Apa Itu Monostable Multivibrator?", "id": "Menghasilkan Pulsa Tunggal." },
  { "en": "Apa Itu One-Shot?", "id": "Nama Lain Untuk Monostable." },
  { "en": "Apa Itu Astable Multivibrator?", "id": "Menghasilkan Aliran Pulsa." },
  { "en": "Apa Itu Osilator?", "id": "Nama Lain Untuk Astable." },
  { "en": "Apa Itu Osilator Cincin?", "id": "Rantai Inverter Ganjil." },
  { "en": "Apa Itu Osilator Relaksasi?", "id": "Osilator Berbasis Jaringan RC." },
  { "en": "Apa Itu Osilator Kristal?", "id": "Osilator Sangat Stabil." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Prinsip Di Balik Osilator Kristal." },
  { "en": "Apa Itu Phase-Locked Loop (PLL)?", "id": "Sirkuit Untuk Sintesis Frekuensi." },
  { "en": "Apa Itu Voltage-Controlled Oscillator (VCO)?", "id": "Frekuensi Output Dikontrol Tegangan." },
  { "en": "Apa Itu Phase Detector?", "id": "Membandingkan Fasa Dua Sinyal." },
  { "en": "Apa Itu Loop Filter?", "id": "Filter Low-pass Dalam PLL." },
  { "en": "Apa Itu Prescaler?", "id": "Pembagi Frekuensi." },
  { "en": "Apa Itu Delay-Locked Loop (DLL)?", "id": "Sirkuit Untuk Menyelaraskan Clock." },
  { "en": "Apa Perbedaan PLL Dan DLL?", "id": "PLL Mengalikan, DLL Hanya Menunda." },
  { "en": "Apa Itu Clock Tree?", "id": "Jaringan Distribusi Sinyal Clock." },
  { "en": "Apa Tujuan Clock Tree?", "id": "Untuk Meminimalkan Clock Skew." },
  { "en": "Apa Itu Clock Buffer?", "id": "Menguatkan Sinyal Clock." },
  { "en": "Apa Itu Gated Clock?", "id": "Clock Yang Dapat Dimatikan." },
  { "en": "Mengapa Menggunakan Gated Clock?", "id": "Untuk Menghemat Daya." },
  { "en": "Apa Itu Glitch Pada Gated Clock?", "id": "Pulsa Palsu Yang Dapat Dihasilkan." },
  { "en": "Apa Itu Clock Enable?", "id": "Alternatif Aman Untuk Clock Gating." },
  { "en": "Apa Itu Desain Multi-Clock?", "id": "Sistem Dengan Beberapa Domain Clock." },
  { "en": "Apa Itu Synchronous Design?", "id": "Desain Berbasis Sinyal Clock." },
  { "en": "Apa Itu Asynchronous Design?", "id": "Desain Tanpa Sinyal Clock." },
  { "en": "Apa Itu Skema Encoding?", "id": "Aturan Untuk Merepresentasikan Data." },
  { "en": "Apa Itu Manchester Encoding?", "id": "Menggabungkan Clock Dan Data." },
  { "en": "Apa Itu Non-Return-to-Zero (NRZ)?", "id": "Skema Encoding Sederhana." },
  { "en": "Apa Itu Non-Return-to-Zero Inverted (NRZI)?", "id": "Transisi Mewakili Bit 1." },
  { "en": "Apa Itu 8b/10b Encoding?", "id": "Memetakan 8 Bit Ke 10 Bit." },
  { "en": "Mengapa 8b/10b Digunakan?", "id": "Menjamin Transisi Sinyal." },
  { "en": "Apa Itu DC Balance?", "id": "Jumlah 1 Dan 0 Seimbang." },
  { "en": "Apa Itu Disparity?", "id": "Perbedaan Antara Jumlah 1 Dan 0." },
  { "en": "Apa Itu Scrambler?", "id": "Membuat Data Terlihat Acak." },
  { "en": "Apa Itu Descrambler?", "id": "Mengembalikan Data Asli." },
  { "en": "Apa Itu Linear Feedback Shift Register (LFSR)?", "id": "Digunakan Untuk Scrambler." },
  { "en": "Apa Itu Pseudo-Random Binary Sequence (PRBS)?", "id": "Urutan Acak Semu." },
  { "en": "Apa Itu Sistem Berbasis Prosesor?", "id": "Desain Yang Mengandung Prosesor." },
  { "en": "Apa Itu Datapath?", "id": "Bagian Yang Melakukan Operasi Data." },
  { "en": "Apa Itu Control Path?", "id": "Bagian Yang Mengontrol Datapath." },
  { "en": "Apa Itu Instruction Decoder?", "id": "Menerjemahkan Instruksi." },
  { "en": "Apa Itu Microcode?", "id": "Implementasi Unit Kontrol." },
  { "en": "Apa Itu Hardwired Control?", "id": "Unit Kontrol Berbasis Logika." },
  { "en": "Apa Itu Memory-Mapped I/O?", "id": "Perangkat I/O Diperlakukan Seperti." },
  { "en": "Apa Itu Port-Mapped I/O?", "id": "Menggunakan Ruang Alamat I/O." },
  { "en": "Apa Itu Interrupt Request (IRQ)?", "id": "Sinyal Permintaan Interupsi." },
  { "en": "Apa Itu Interrupt Vector?", "id": "Alamat Dari Rutin Interupsi." },
  { "en": "Apa Itu Interrupt Service Routine (ISR)?", "id": "Kode Yang Menangani Interupsi." },
  { "en": "Apa Itu Direct Memory Access (DMA)?", "id": "Transfer Data Tanpa Melibatkan." },
  { "en": "Apa Itu Bus Arbitration?", "id": "Mengontrol Siapa Yang Menggunakan." },
  { "en": "Apa Itu Bus Master?", "id": "Perangkat Yang Memulai Transfer." },
  { "en": "Apa Itu Bus Slave?", "id": "Perangkat Yang Merespons." },
  { "en": "Apa Itu Protokol Bus?", "id": "Aturan Untuk Komunikasi Bus." },
  { "en": "Apa Itu AMBA (Advanced Microcontroller Bus Architecture)?", "id": "Standar Bus On-Chip." },
  { "en": "Apa Itu AXI (Advanced eXtensible Interface)?", "id": "Protokol Kinerja Tinggi." },
  { "en": "Apa Itu Channel Tulis?", "id": "Kanal Untuk Operasi Tulis." },
  { "en": "Apa Itu Channel Baca?", "id": "Kanal Untuk Operasi Baca." },
  { "en": "Apa Itu Handshake Valid/Ready?", "id": "Mekanisme Kontrol Aliran." },
  { "en": "Apa Itu AHB (Advanced High-performance Bus)?", "id": "Bus AMBA Lainnya." },
  { "en": "Apa Itu APB (Advanced Peripheral Bus)?", "id": "Bus Untuk Periferal." },
  { "en": "Apa Itu Wishbone?", "id": "Spesifikasi Bus On-Chip." },
  { "en": "Apa Itu Logika Dapat Dikonfigurasi?", "id": "Nama Lain Programmable Logic." },
  { "en": "Apa Itu Bitstream?", "id": "File Konfigurasi Untuk FPGA." },
  { "en": "Apa Itu Konfigurasi FPGA?", "id": "Proses Memuat Bitstream." },
  { "en": "Apa Itu Partial Reconfiguration?", "id": "Mengkonfigurasi Ulang Sebagian FPGA." },
  { "en": "Apa Itu Sintesis Tingkat Tinggi?", "id": "Membuat HDL Dari C/C++." },
  { "en": "Apa Itu Blok IP?", "id": "Blok Desain Siap Pakai." },
  { "en": "Apa Itu SoC (System-on-Chip)?", "id": "Seluruh Sistem Dalam Satu Chip." },
  { "en": "Apa Itu NoC (Network-on-Chip)?", "id": "Jaringan Komunikasi Di Dalam Chip." },
  { "en": "Apa Itu Low Power Design?", "id": "Nama Lain Desain Daya Rendah." },
  { "en": "Apa Itu Dynamic Power?", "id": "Nama Lain Daya Dinamis." },
  { "en": "Apa Itu Static Power?", "id": "Nama Lain Daya Statis." },
  { "en": "Apa Itu Multi-Voltage Design?", "id": "Desain Menggunakan Beberapa Tegangan." },
  { "en": "Apa Itu Power Domain?", "id": "Bagian Chip Dengan Tegangan." },
  { "en": "Apa Itu State Retention?", "id": "Menyimpan Keadaan Saat Daya Mati." },
  { "en": "Apa Itu Isolation Cell?", "id": "Mengisolasi Sinyal Antar Power." },
  { "en": "Apa Itu Physical Design?", "id": "Proses Tata Letak Fisik." },
  { "en": "Apa Itu Floorplanning?", "id": "Menempatkan Blok-blok Utama." },
  { "en": "Apa Itu Placement?", "id": "Menempatkan Sel-sel Standar." },
  { "en": "Apa Itu Routing?", "id": "Menghubungkan Sel-sel." },
  { "en": "Apa Itu Timing Closure?", "id": "Memenuhi Semua Kendala Waktu." },
  { "en": "Apa Itu Signal Integrity?", "id": "Nama Lain Integritas Sinyal." },
  { "en": "Apa Itu Power Integrity?", "id": "Nama Lain Integritas Daya." },
  { "en": "Apa Itu Crosstalk?", "id": "Gangguan Antar Jalur." },
  { "en": "Apa Itu IR Drop?", "id": "Penurunan Tegangan." },
  { "en": "Apa Itu Electromigration?", "id": "Perpindahan Atom Logam." },
  { "en": "Apa Itu Verifikasi Fisik?", "id": "Memeriksa Tata Letak." },
  { "en": "Apa Itu DRC (Design Rule Check)?", "id": "Memeriksa Aturan Desain." },
  { "en": "Apa Itu LVS (Layout Versus Schematic)?", "id": "Membandingkan Tata Letak." },
  { "en": "Apa Itu Ekstraksi Parasitik?", "id": "Mengekstrak R, C, L." },
  { "en": "Apa Itu Tape-out?", "id": "Mengirim Desain Ke Pabrik." },
  { "en": "Apa Itu GDSII?", "id": "Format File Tata Letak." },
  { "en": "Apa Itu Desain Full Custom?", "id": "Setiap Transistor Didesain Manual." },
  { "en": "Apa Itu Desain Semi Custom?", "id": "Menggunakan Sel Standar." },
  { "en": "Apa Itu Foundry?", "id": "Pabrik Fabrikasi Semikonduktor." },
  { "en": "Apa Itu Process Node?", "id": "Ukuran Teknologi Fabrikasi." },
  { "en": "Apa Itu Desain Digital?", "id": "Mendesain Sistem Dengan Logika." },
  { "en": "Apa Itu Sistem Digital?", "id": "Sistem Yang Menggunakan Sinyal." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Dengan Nilai Diskrit." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Dengan Nilai Kontinu." },
  { "en": "Apa Itu Bit?", "id": "Unit Informasi Dasar." },
  { "en": "Apa Itu Byte?", "id": "Sekelompok Delapan Bit." },
  { "en": "Apa Itu Word?", "id": "Ukuran Data Asli Prosesor." },
  { "en": "Apa Itu Nibble?", "id": "Sekelompok Empat Bit." },
  { "en": "Apa Itu Sistem Oktal?", "id": "Sistem Bilangan Berbasis Delapan." },
  { "en": "Bagaimana Cara Mengubah Biner Ke Oktal?", "id": "Kelompokkan Tiga Bit." },
  { "en": "Bagaimana Cara Mengubah Biner Ke Heksadesimal?", "id": "Kelompokkan Empat Bit." },
  { "en": "Apa Itu Penjumlahan Biner?", "id": "Operasi Penjumlahan Pada Bilangan Biner." },
  { "en": "Apa Itu Pengurangan Biner?", "id": "Operasi Pengurangan Pada Bilangan Biner." },
  { "en": "Apa Itu Komplemen Satu?", "id": "Membalikkan Semua Bit Suatu Bilangan." },
  { "en": "Apa Itu Aksioma Aljabar Boolean?", "id": "Aturan Dasar Aljabar Boolean." },
  { "en": "Apa Itu Hukum Idempoten?", "id": "A DAN A = A." },
  { "en": "Apa Itu Hukum Komutatif?", "id": "A DAN B = B DAN A." },
  { "en": "Apa Itu Hukum Asosiatif?", "id": "(A DAN B) DAN C." },
  { "en": "Apa Itu Hukum Distributif?", "id": "A DAN (B ATAU C)." },
  { "en": "Apa Itu Hukum Penyerapan?", "id": "A DAN (A ATAU B) = A." },
  { "en": "Apa Itu Teorema Konsensus?", "id": "Teorema Untuk Menyederhanakan Ekspresi." },
  { "en": "Apa Itu Dualitas?", "id": "Menukar AND Dengan OR, 0 Dengan 1." },
  { "en": "Apa Itu Fungsi Boolean?", "id": "Ekspresi Yang Menghasilkan Nilai Boolean." },
  { "en": "Apa Itu Bentuk Normal Disjungtif (DNF)?", "id": "Bentuk SOP (Sum of Products)." },
  { "en": "Apa Itu Bentuk Normal Konjungtif (CNF)?", "id": "Bentuk POS (Product of Sums)." },
  { "en": "Apa Itu Fungsi Lengkap Secara Fungsional?", "id": "Satu Set Operator Logika." },
  { "en": "Apakah {AND, OR, NOT} Lengkap?", "id": "Ya, Itu Adalah Set Lengkap." },
  { "en": "Apakah {NAND} Lengkap?", "id": "Ya, Gerbang NAND Adalah Universal." },
  { "en": "Apakah {NOR} Lengkap?", "id": "Ya, Gerbang NOR Adalah Universal." },
  { "en": "Apakah {XOR} Lengkap?", "id": "Tidak, XOR Saja Tidak Lengkap." },
  { "en": "Apa Itu Diagram Venn?", "id": "Representasi Grafis Dari Himpunan." },
  { "en": "Bagaimana Diagram Venn Merepresentasikan Logika?", "id": "Dengan Area Tumpang Tindih." },
  { "en": "Apa Itu Logika Proporsional?", "id": "Cabang Logika Formal." },
  { "en": "Apa Itu Transistor Bipolar Junction (BJT)?", "id": "Jenis Transistor." },
  { "en": "Apa Dua Tipe BJT?", "id": "NPN Dan PNP." },
  { "en": "Apa Tiga Wilayah Operasi BJT?", "id": "Cutoff, Aktif, Dan Saturasi." },
  { "en": "Apa Itu Penguatan Arus (Beta)?", "id": "Rasio Arus Kolektor Terhadap Basis." },
  { "en": "Apa Itu Saklar Transistor?", "id": "Menggunakan Transistor Dalam Mode Cutoff." },
  { "en": "Apa Itu Waktu Tunda Penyimpanan?", "id": "Penundaan Mematikan Transistor Bipolar." },
  { "en": "Apa Itu Logika Schottky TTL?", "id": "Varian TTL Cepat." },
  { "en": "Apa Itu Logika CMOS Kecepatan Tinggi?", "id": "Varian CMOS Dengan Kecepatan Mirip TTL." },
  { "en": "Apa Itu Level Tegangan CMOS?", "id": "Mendekati VCC Untuk Tinggi, GND Untuk Rendah." },
  { "en": "Apa Itu Level Tegangan TTL?", "id": "Memiliki Rentang Tegangan Yang Lebih Ketat." },
  { "en": "Apa Itu Input Terapung (Floating)?", "id": "Input Yang Tidak Terhubung." },
  { "en": "Apa Masalah Input CMOS Terapung?", "id": "Dapat Menyebabkan Konsumsi Arus Berlebih." },
  { "en": "Apa Itu Sirkuit Terintegrasi Skala Sangat Besar?", "id": "Nama Lain Untuk VLSI." },
  { "en": "Apa Itu Desain Sistem Digital?", "id": "Merancang Sistem Menggunakan Komponen Digital." },
  { "en": "Apa Itu Pendekatan Top-Down?", "id": "Memulai Dari Sistem Dan Turun." },
  { "en": "Apa Itu Pendekatan Bottom-Up?", "id": "Memulai Dari Gerbang Dan Naik." },
  { "en": "Apa Itu Verifikasi Desain?", "id": "Memastikan Desain Bekerja Sesuai Spesifikasi." },
  { "en": "Apa Itu Pengujian Desain?", "id": "Memastikan Chip Yang Dibuat Bebas." },
  { "en": "Apa Perbedaan Verifikasi Dan Pengujian?", "id": "Verifikasi Untuk Desain, Pengujian Untuk Fisik." },
  { "en": "Apa Itu Tabel Transisi Keadaan?", "id": "Menunjukkan Transisi Antar Keadaan." },
  { "en": "Apa Itu Keadaan Ekuivalen?", "id": "Dua Keadaan Dengan Perilaku Sama." },
  { "en": "Apa Itu Partisi Keadaan?", "id": "Metode Untuk Menemukan Keadaan Ekuivalen." },
  { "en": "Apa Itu Tabel Implikasi?", "id": "Alat Lain Untuk Reduksi Keadaan." },
  { "en": "Apa Itu Mesin Keadaan Tereduksi?", "id": "Mesin Keadaan Dengan Jumlah Minimum." },
  { "en": "Apa Itu Dekomposisi?", "id": "Memecah Mesin Keadaan Kompleks." },
  { "en": "Apa Itu Dekomposisi Paralel?", "id": "Memecah Menjadi Mesin Paralel." },
  { "en": "Apa Itu Dekomposisi Serial?", "id": "Memecah Menjadi Mesin Berurutan." },
  { "en": "Apa Itu Sirkuit Dapat Diandalkan?", "id": "Desain Yang Memperhitungkan Kemungkinan." },
  { "en": "Apa Itu Analisis Hazard?", "id": "Mengidentifikasi Potensi Hazard Dalam Sirkuit." },
  { "en": "Apa Itu Desain Bebas Hazard?", "id": "Menambahkan Term Redundan Untuk Menghilangkan." },
  { "en": "Apa Itu Sirkuit Dapat Diprogram Ulang?", "id": "Fungsinya Dapat Diubah." },
  { "en": "Apa Itu Pemrograman Sekering?", "id": "Membakar Sekering Internal Untuk Pemrograman." },
  { "en": "Apa Itu Sel Memori Konfigurasi?", "id": "Elemen Memori Yang Menyimpan Konfigurasi." },
  { "en": "Apa Itu Antarmuka Pemrograman?", "id": "Pin Dan Protokol Untuk Memprogram." },
  { "en": "Apa Itu Peta Memori?", "id": "Alokasi Alamat Untuk Perangkat." },
  { "en": "Apa Itu Ruang I/O (Input/Output)?", "id": "Ruang Alamat Terpisah Untuk I/O." },
  { "en": "Apa Itu Logika Perekat (Glue Logic)?", "id": "Sirkuit Logika Sederhana Untuk Menghubungkan." },
  { "en": "Apa Itu Bus Backplane?", "id": "Bus Yang Menghubungkan Beberapa Papan." },
  { "en": "Apa Itu Standar Bus VME?", "id": "Bus Populer Untuk Sistem Embedded." },
  { "en": "Apa Itu Logika Kombinasi Aritmetika?", "id": "Sirkuit Kombinasi Untuk Operasi Aritmetika." },
  { "en": "Apa Itu Penjumlah Paralel Biner?", "id": "Nama Lain Untuk Ripple-Carry Adder." },
  { "en": "Apa Itu Magnitudo Komparator?", "id": "Nama Lain Untuk Komparator Digital." },
  { "en": "Apa Itu Unit Logika Aritmetika?", "id": "Nama Lain Untuk ALU." },
  { "en": "Apa Itu Pengganda Kombinasional?", "id": "Pengganda Yang Diimplementasikan Dengan Logika." },
  { "en": "Apa Itu Pengganda Sekuensial?", "id": "Pengganda Yang Menggunakan Register Geser." },
  { "en": "Apa Itu Desain Modular?", "id": "Membangun Sirkuit Dari Modul." },
  { "en": "Apa Itu Penggunaan Kembali Desain?", "id": "Menggunakan Kembali Modul Desain." },
  { "en": "Apa Itu Blok IP (Intellectual Property)?", "id": "Modul Desain Siap Pakai." },
  { "en": "Apa Itu Pengujian Fungsional?", "id": "Memverifikasi Fungsionalitas Logika." },
  { "en": "Apa Itu Sirkuit Diagnostik?", "id": "Sirkuit Tambahan Untuk Membantu Pengujian." },
  { "en": "Apa Itu Penundaan Inersia?", "id": "Pulsa Pendek Diabaikan." },
  { "en": "Apa Itu Penundaan Transport?", "id": "Input Direproduksi Di Output." },
  { "en": "Apa Itu Model Penundaan?", "id": "Cara Mensimulasikan Penundaan Komponen." },
  { "en": "Apa Itu At-Speed Test?", "id": "Pengujian Pada Kecepatan Operasi Penuh." },
  { "en": "Apa Itu Yield?", "id": "Persentase Perangkat Yang Berfungsi." },
  { "en": "Apa Itu Cacat Manufaktur?", "id": "Ketidaksempurnaan Selama Proses Produksi." },
  { "en": "Apa Itu Cacat Jembatan?", "id": "Hubung Singkat Yang Tidak Diinginkan." },
  { "en": "Apa Itu Cacat Terbuka?", "id": "Koneksi Yang Terputus." },
  { "en": "Apa Itu Toleransi Kesalahan?", "id": "Kemampuan Beroperasi Meski Ada Kesalahan." },
  { "en": "Apa Itu Degradasi Bertahap?", "id": "Penurunan Kinerja Secara Bertahap." },
  { "en": "Apa Itu Sirkuit Self-Checking?", "id": "Sirkuit Yang Dapat Mendeteksi Kesalahan." },
  { "en": "Apa Itu Kode pendeteksi Kesalahan?", "id": "Menambahkan Redundansi Untuk Mendeteksi." },
  { "en": "Apa Itu Kode Pengoreksi Kesalahan?", "id": "Menambahkan Redundansi Untuk Memperbaiki." },
  { "en": "Apa Itu Redundansi Perangkat Keras?", "id": "Menggunakan Komponen Perangkat Keras Ekstra." },
  { "en": "Apa Itu Redundansi Perangkat Lunak?", "id": "Menggunakan Perangkat Lunak Ekstra." },
  { "en": "Apa Itu Redundansi Waktu?", "id": "Mengulangi Operasi." },
  { "en": "Apa Itu Redundansi Informasi?", "id": "Menggunakan Kode Koreksi Kesalahan." },
  { "en": "Apa Itu Sinyal?", "id": "Besaran Fisik Yang Berubah." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Dengan Nilai Kontinu." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Dengan Nilai Diskrit." },
  { "en": "Apa Itu Discretization?", "id": "Mengubah Sinyal Kontinu Menjadi Diskrit." },
  { "en": "Apa Itu Sampling?", "id": "Mengukur Sinyal Analog Pada Waktu Diskrit." },
  { "en": "Apa Itu Kuantisasi?", "id": "Merepresentasikan Sampel Dengan Nilai Diskrit." },
  { "en": "Apa Itu Pengkodean?", "id": "Memberi Kode Biner Pada Nilai." },
  { "en": "Apa Itu Sistem Logika?", "id": "Sistem Yang Beroperasi Berdasarkan Aturan Logika." },
  { "en": "Apa Itu Postulat Huntington?", "id": "Aksioma Dasar Untuk Aljabar Boolean." },
  { "en": "Apa Itu Prinsip Dualitas?", "id": "Setiap Teorema Boolean Memiliki Dual." },
  { "en": "Apa Itu Operator Biner?", "id": "Operator Yang Bekerja Pada Dua Operand." },
  { "en": "Apa Itu Operator Unary?", "id": "Operator Yang Bekerja Pada Satu Operand." },
  { "en": "Apa Contoh Operator Unary?", "id": "Gerbang NOT (Inverter)." },
  { "en": "Apa Itu Fungsi Identitas?", "id": "A DAN 1 = A." },
  { "en": "Apa Itu Fungsi Null?", "id": "A DAN 0 = 0." },
  { "en": "Apa Itu Hukum Involusi?", "id": "BUKAN(BUKAN A) = A." },
  { "en": "Apa Itu Hukum Komplementer?", "id": "A ATAU BUKAN A = 1." },
  { "en": "Apa Itu Representasi Kanonik?", "id": "Bentuk Standar Unik." },
  { "en": "Apa Itu Term Produk?", "id": "Literal Yang Di-AND-kan." },
  { "en": "Apa Itu Term Jumlah?", "id": "Literal Yang Di-OR-kan." },
  { "en": "Apa Itu Penyederhanaan Logika?", "id": "Mengurangi Kompleksitas Sirkuit." },
  { "en": "Apa Tujuan Penyederhanaan?", "id": "Mengurangi Biaya, Meningkatkan Kecepatan." },
  { "en": "Apa Itu Logika Kombinasi?", "id": "Sinonim Sirkuit Kombinasional." },
  { "en": "Apa Itu Desain Kombinasional?", "id": "Proses Merancang Sirkuit Kombinasional." },
  { "en": "Apa Itu Analisis Kombinasional?", "id": "Menentukan Fungsi Sirkuit." },
  { "en": "Apa Itu Penjumlah Setengah?", "id": "Nama Lain Half Adder." },
  { "en": "Apa Itu Penjumlah Penuh?", "id": "Nama Lain Full Adder." },
  { "en": "Apa Itu Pengurang Setengah?", "id": "Mengurangi Dua Bit." },
  { "en": "Apa Itu Pengurang Penuh?", "id": "Mengurangi Tiga Bit (Dengan Pinjam)." },
  { "en": "Apa Itu Sirkuit Penambah-Pengurang?", "id": "Sirkuit Yang Dapat Melakukan Keduanya." },
  { "en": "Apa Itu Bit Tanda?", "id": "Bit Paling Kiri." },
  { "en": "Apa Itu Ekstensi Tanda?", "id": "Memperluas Bilangan Bertanda." },
  { "en": "Apa Itu Detektor Overflow?", "id": "Sirkuit Untuk Mendeteksi Overflow." },
  { "en": "Apa Itu Logika Sekuensial?", "id": "Sinonim Sirkuit Sekuensial." },
  { "en": "Apa Itu Model Sirkuit Sekuensial?", "id": "Logika Kombinasi Dengan Elemen Memori." },
  { "en": "Apa Itu Latch SR Berbasis NOR?", "id": "Dua Gerbang NOR Terhubung Silang." },
  { "en": "Apa Itu Latch SR Berbasis NAND?", "id": "Dua Gerbang NAND Terhubung Silang." },
  { "en": "Apa Itu Sinyal Enable?", "id": "Sinyal Kontrol Untuk Mengaktifkan." },
  { "en": "Apa Itu Latch D Transparan?", "id": "Output Mengikuti Input Saat Enable." },
  { "en": "Apa Itu Pulsa Clock?", "id": "Sinyal Clock." },
  { "en": "Apa Itu Flip-Flop Pemicu Tepi?", "id": "Hanya Berubah Saat Tepi Clock." },
  { "en": "Apa Itu Flip-Flop Master-Slave?", "id": "Struktur Menggunakan Dua Latch." },
  { "en": "Apa Itu Input Asinkron?", "id": "Input Yang Mengesampingkan Clock." },
  { "en": "Contoh Input Asinkron Adalah Apa?", "id": "Preset Dan Clear." },
  { "en": "Apa Itu Tabel Karakteristik?", "id": "Menjelaskan Perilaku Logika Flip-Flop." },
  { "en": "Apa Itu Persamaan Karakteristik?", "id": "Ekspresi Aljabar Untuk Tabel." },
  { "en": "Apa Itu Pemicuan Tepi Positif?", "id": "Nama Lain Tepi Naik." },
  { "en": "Apa Itu Pemicuan Tepi Negatif?", "id": "Nama Lain Tepi Turun." },
  { "en": "Apa Itu Mesin Keadaan Sinkron?", "id": "Mesin Keadaan Yang Digerakkan Clock." },
  { "en": "Apa Itu Reduksi Keadaan?", "id": "Menghilangkan Keadaan Yang Ekuivalen." },
  { "en": "Apa Itu Penugasan Keadaan?", "id": "Memberi Kode Biner Ke Keadaan." },
  { "en": "Apa Itu Kode Gray?", "id": "Hanya Satu Bit Berubah." },
  { "en": "Kapan Kode Gray Digunakan?", "id": "Untuk Menghindari Glitch Dalam Penghitung." },
  { "en": "Apa Itu Penghitung Modulo-N?", "id": "Penghitung Yang Menghitung Hingga N-1." },
  { "en": "Apa Itu Penghitung Dekade?", "id": "Penghitung Modulo-10." },
  { "en": "Apa Itu Desain Modular?", "id": "Membangun Sistem Dari Modul." },
  { "en": "Apa Itu Sirkuit Terintegrasi (IC) TTL Seri 7400?", "id": "Keluarga Logika TTL Klasik." },
  { "en": "Apa Itu Sirkuit Terintegrasi (IC) CMOS Seri 4000?", "id": "Keluarga Logika CMOS Awal." },
  { "en": "Apa Itu Pemrograman Perangkat Logika?", "id": "Mengkonfigurasi Fungsi Perangkat." },
  { "en": "Apa Itu Peta Sekering?", "id": "File Yang Mendefinisikan Koneksi." },
  { "en": "Apa Itu Arsitektur CPLD?", "id": "Makrosel Terhubung Melalui Matriks." },
  { "en": "Apa Itu Arsitektur FPGA?", "id": "Blok Logika Terhubung Melalui Interkoneksi." },
  { "en": "Apa Itu Blok I/O (Input/Output)?", "id": "Antarmuka Ke Pin Eksternal." },
  { "en": "Apa Itu Pustaka Komponen?", "id": "Kumpulan Sirkuit Pra-desain." },
  { "en": "Apa Itu Entitas?", "id": "Deskripsi Antarmuka Dalam VHDL." },
  { "en": "Apa Itu Arsitektur?", "id": "Deskripsi Perilaku Dalam VHDL." },
  { "en": "Apa Itu Pernyataan Konkuren?", "id": "Pernyataan Yang Dieksekusi Paralel." },
  { "en": "Apa Itu Pernyataan Sekuensial?", "id": "Pernyataan Yang Dieksekusi Berurutan." },
  { "en": "Apa Itu Pernyataan Proses?", "id": "Berisi Pernyataan Sekuensial." },
  { "en": "Apa Itu Daftar Sensitivitas?", "id": "Sinyal Yang Memicu Proses." },
  { "en": "Apa Itu Modul?", "id": "Unit Desain Dasar Dalam Verilog." },
  { "en": "Apa Itu Blok `always`?", "id": "Mirip Dengan Proses Dalam VHDL." },
  { "en": "Apa Itu Blok `initial`?", "id": "Dieksekusi Sekali Di Awal." },
  { "en": "Apa Itu Penugasan Blocking?", "id": "Dieksekusi Secara Berurutan." },
  { "en": "Apa Itu Penugasan Non-Blocking?", "id": "Dieksekusi Secara Paralel." },
  { "en": "Apa Itu Jalur Data?", "id": "Bagian Sirkuit Yang Memproses Data." },
  { "en": "Apa Itu Jalur Kontrol?", "id": "Bagian Sirkuit Yang Mengontrol." },
  { "en": "Apa Itu Mesin Algoritmik Keadaan (ASM)?", "id": "Metode Untuk Mendesain FSM." },
  { "en": "Apa Itu Bagan ASM?", "id": "Representasi Grafis Mirip Diagram Alur." },
  { "en": "Apa Itu Kotak Keadaan?", "id": "Mewakili Satu Keadaan." },
  { "en": "Apa Itu Kotak Keputusan?", "id": "Mewakili Input Kondisional." },
  { "en": "Apa Itu Kotak Output Kondisional?", "id": "Mewakili Output Mealy." },
  { "en": "Apa Itu Level Transfer Register (RTL)?", "id": "Abstraksi Desain Logika." },
  { "en": "Apa Itu Operasi Mikro?", "id": "Operasi Elementer Pada Register." },
  { "en": "Apa Itu Bahasa Transfer Register?", "id": "Notasi Simbolik Untuk Operasi." },
  { "en": "Apa Itu Sistem Memori?", "id": "Hierarki Perangkat Penyimpanan." },
  { "en": "Apa Itu Hirarki Memori?", "id": "Cache, Memori Utama, Penyimpanan." },
  { "en": "Apa Itu Cache?", "id": "Memori Kecil Dan Cepat." },
  { "en": "Apa Itu Prinsip Lokalitas?", "id": "Program Cenderung Mengakses Data." },
  { "en": "Apa Itu Lokalitas Temporal?", "id": "Menggunakan Kembali Data." },
  { "en": "Apa Itu Lokalitas Spasial?", "id": "Menggunakan Data Yang Berdekatan." },
  { "en": "Apa Itu Sirkuit Logika Dinamis?", "id": "Menggunakan Muatan Tersimpan." },
  { "en": "Apa Itu Logika Domino?", "id": "Jenis Logika Dinamis." },
  { "en": "Apa Itu Arus Crowbar?", "id": "Hubung Singkat Sesaat Dalam CMOS." },
  { "en": "Apa Itu Latch-Up?", "id": "Kondisi Hubung Singkat." },
  { "en": "Apa Itu Struktur SCR Parasitik?", "id": "Penyebab Latch-Up Dalam CMOS." },
  { "en": "Apa Itu Penjaga Cincin (Guard Ring)?", "id": "Struktur Untuk Mencegah Latch-Up." },
  { "en": "Apa Itu Komputasi Reversibel?", "id": "Logika Dimana Input Dapat." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Menggunakan Fenomena Kuantum." },
  { "en": "Apa Itu Qubit?", "id": "Bit Kuantum." },
  { "en": "Apa Itu Gerbang Kuantum?", "id": "Operasi Logika Pada Qubit." },
  { "en": "Apa Itu Superposisi?", "id": "Qubit Berada Dalam Banyak." },
  { "en": "Apa Itu Entanglement?", "id": "Keterkaitan Antar Qubit." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Arsitektur Yang Meniru Otak." },
  { "en": "Apa Itu Neuron Buatan?", "id": "Model Matematis Dari Neuron." },
  { "en": "Apa Itu Sinapsis?", "id": "Koneksi Antara Neuron." },
  { "en": "Apa Itu Bobot Sinaptik?", "id": "Kekuatan Koneksi." },
  { "en": "Apa Itu Jaringan Saraf Pulsed (SNN)?", "id": "Jaringan Saraf Yang Berkomunikasi." },
  { "en": "Apa Itu Desain Berbasis Memori?", "id": "Menggunakan Memori Untuk Mengimplementasikan Logika." },
  { "en": "Apa Itu Look-Up Table (LUT)?", "id": "Memori Kecil Sebagai Elemen Logika." },
  { "en": "Bagaimana LUT Mengimplementasikan Fungsi?", "id": "Dengan Menyimpan Tabel Kebenaran." },
  { "en": "Apa Itu Multiplexer Pohon?", "id": "Struktur Multiplexer Untuk Fungsi." },
  { "en": "Apa Itu Shannon's Expansion?", "id": "Teorema Untuk Mendekomposisi Fungsi." },
  { "en": "Apa Itu Logika Aritmetika?", "id": "Sirkuit Untuk Operasi Aritmetika." },
  { "en": "Apa Itu Deteksi Paritas?", "id": "Memeriksa Apakah Jumlah Bit." },
  { "en": "Apa Itu Pohon Paritas?", "id": "Struktur Efisien Untuk Menghasilkan." },
  { "en": "Apa Itu Kode Koreksi Kesalahan?", "id": "Kode Untuk Memperbaiki Kesalahan." },
  { "en": "Apa Itu Jarak Kode?", "id": "Jarak Hamming Minimum." },
  { "en": "Apa Itu Kemampuan Koreksi?", "id": "Jumlah Kesalahan Yang Dapat." },
  { "en": "Apa Itu Kemampuan Deteksi?", "id": "Jumlah Kesalahan Yang Dapat." },
  { "en": "Apa Itu Redundansi?", "id": "Bit Ekstra Yang Ditambahkan." },
  { "en": "Apa Itu Register Geser Umpan Balik Linier?", "id": "Nama Lain Untuk LFSR." },
  { "en": "Apa Itu Polinomial Generator?", "id": "Mendefinisikan Umpan Balik LFSR." },
  { "en": "Apa Itu Analisis Tanda Tangan?", "id": "Teknik Kompresi Uji." },
  { "en": "Apa Itu Aliasing?", "id": "Dua Respons Berbeda Menghasilkan." },
  { "en": "Apa Itu Sistem Toleran Kesalahan?", "id": "Sistem Yang Dapat Beroperasi." },
  { "en": "Apa Itu Topologi Jaringan?", "id": "Struktur Koneksi." },
  { "en": "Apa Itu Jaringan On-Chip (NoC)?", "id": "Jaringan Komunikasi Di Dalam Chip." },
  { "en": "Apa Itu Paket?", "id": "Unit Data Dalam Jaringan." },
  { "en": "Apa Itu Flit?", "id": "Unit Kontrol Aliran." },
  { "en": "Apa Itu Header?", "id": "Berisi Informasi Perutean." },
  { "en": "Apa Itu Payload?", "id": "Data Sebenarnya." },
  { "en": "Apa Itu Tail?", "id": "Penanda Akhir Paket." },
  { "en": "Apa Itu Perutean (Routing)?", "id": "Menentukan Jalur Paket." },
  { "en": "Apa Itu Perutean Deterministik?", "id": "Jalur Selalu Sama." },
  { "en": "Apa Itu Perutean Adaptif?", "id": "Jalur Dapat Berubah." },
  { "en": "Apa Itu Deadlock?", "id": "Situasi Saling Tunggu." },
  { "en": "Apa Itu Livelock?", "id": "Paket Terus Bergerak Tapi." },
  { "en": "Apa Itu Saluran Virtual?", "id": "Membagi Buffer Fisik." },
  { "en": "Apa Itu Kontrol Aliran Kredit?", "id": "Mekanisme Kontrol Aliran." },
  { "en": "Apa Itu Desain Sinkron Global?", "id": "Semua Bagian Berbagi Clock." },
  { "en": "Apa Itu Desain GALS (Globally Asynchronous, Locally Synchronous)?", "id": "Pendekatan Hibrida." },
  { "en": "Apa Itu Pausible Clocking?", "id": "Clock Yang Dapat Dihentikan." },
  { "en": "Apa Itu Desain Berbasis Waktu?", "id": "Mengandalkan Penundaan Untuk Fungsionalitas." },
  { "en": "Apa Itu Gerbang Muller C?", "id": "Gerbang Untuk Sinkronisasi Asinkron." },
  { "en": "Apa Itu Indikasi Penyelesaian?", "id": "Sinyal Yang Menandakan Selesai." },
  { "en": "Apa Itu Protokol Handshake?", "id": "Sinyal Permintaan Dan Pengakuan." },
  { "en": "Apa Itu Handshake Dua Fase?", "id": "Hanya Menggunakan Transisi." },
  { "en": "Apa Itu Handshake Empat Fase?", "id": "Menggunakan Level Sinyal." },
  { "en": "Apa Itu Arbitrase?", "id": "Menyelesaikan Permintaan Simultan." },
  { "en": "Apa Itu Elemen Arbiter?", "id": "Sirkuit Untuk Arbitrase." },
  { "en": "Apa Itu Metastabilitas?", "id": "Keadaan Ketiga Antara 0." },
  { "en": "Apa Itu MTBF (Mean Time Between Failures) Metastabilitas?", "id": "Waktu Rata-rata Antara Kegagalan." },
  { "en": "Apa Itu Waktu Resolusi?", "id": "Waktu Untuk Keluar Dari." },
  { "en": "Apa Itu Tegangan Ambang?", "id": "Tegangan Untuk Menyalakan." },
  { "en": "Apa Itu Derau?", "id": "Fluktuasi Acak." },
  { "en": "Apa Itu Margin Derau?", "id": "Kemampuan Menolak Derau." },
  { "en": "Apa Itu Derau Termal?", "id": "Derau Akibat Agitasi Termal." },
  { "en": "Apa Itu Derau Tembak (Shot Noise)?", "id": "Derau Akibat Sifat Diskrit." },
  { "en": "Apa Itu Derau Kedip (Flicker Noise)?", "id": "Derau Frekuensi Rendah." },
  { "en": "Apa Itu Kopling Substrat?", "id": "Derau Yang Merambat." },
  { "en": "Apa Itu Cincin Penjaga?", "id": "Struktur Untuk Mengurangi Kopling." },
  { "en": "Apa Itu Power Supply Rejection Ratio (PSRR)?", "id": "Kemampuan Menolak Derau." },
  { "en": "Apa Itu Common-Mode Rejection Ratio (CMRR)?", "id": "Kemampuan Menolak Sinyal." },
  { "en": "Apa Itu Sinyal Diferensial?", "id": "Menggunakan Sepasang Sinyal." },
  { "en": "Apa Keuntungan Sinyal Diferensial?", "id": "Kekebalan Derau Yang Baik." },
  { "en": "Apa Itu Low-Voltage Differential Signaling (LVDS)?", "id": "Standar Sinyal Diferensial." },
  { "en": "Apa Itu Current-Mode Logic (CML)?", "id": "Logika Diferensial Kecepatan Tinggi." },
  { "en": "Apa Itu Emitter-Coupled Logic (ECL)?", "id": "Keluarga Logika Diferensial." },
  { "en": "Apa Itu Positive-Referenced ECL (PECL)?", "id": "Varian ECL." },
  { "en": "Apa Itu Terminasi Diferensial?", "id": "Resistor Di Antara Pasangan." },
  { "en": "Apa Itu Efek Elektro-Optik?", "id": "Interaksi Antara Cahaya Dan." },
  { "en": "Apa Itu Modulator Mach-Zehnder?", "id": "Modulator Optik." },
  { "en": "Apa Itu Fotonika Silikon?", "id": "Optik Terintegrasi Di Silikon." },
  { "en": "Apa Itu Interkoneksi Optik?", "id": "Menggunakan Cahaya Untuk Komunikasi." },
  { "en": "Apa Itu Desain Berbasis Waktu?", "id": "Memanfaatkan Penundaan Gerbang." },
  { "en": "Apa Itu Logika Propagasi Gelombang?", "id": "Pipeline Tanpa Latch." },
  { "en": "Apa Itu Komputasi Reversibel?", "id": "Dapat Berjalan Mundur." },
  { "en": "Apa Itu Gerbang Reversibel?", "id": "Gerbang Logika Reversibel." },
  { "en": "Apa Itu Gerbang Fredkin?", "id": "Gerbang Reversibel Universal." },
  { "en": "Apa Itu Gerbang Toffoli?", "id": "Gerbang Reversibel Universal Lainnya." },
  { "en": "Apa Itu Prinsip Landauer?", "id": "Batas Energi Untuk Menghapus." },
  { "en": "Apa Itu Logika Adiabatik?", "id": "Mengurangi Disipasi Daya." },
  { "en": "Apa Itu Kuantisasi Vektor?", "id": "Mengkuantisasi Sekelompok Sinyal." },
  { "en": "Apa Itu Pengenalan Pola?", "id": "Mengidentifikasi Pola Dalam Data." },
  { "en": "Apa Itu Jaringan Saraf Tiruan?", "id": "Model Komputasi." },
  { "en": "Apa Itu Pembelajaran Mendalam (Deep Learning)?", "id": "Jaringan Saraf Dengan Banyak." },
  { "en": "Apa Itu Akselerator Perangkat Keras?", "id": "Perangkat Keras Khusus." },
  { "en": "Apa Itu Tensor Processing Unit (TPU)?", "id": "Akselerator Google Untuk AI." },
  { "en": "Apa Itu Pemrosesan In-Memory?", "id": "Komputasi Di Dalam Memori." },
  { "en": "Apa Itu Komputasi Analog?", "id": "Menggunakan Sinyal Kontinu." },
  { "en": "Apa Itu Field-Programmable Analog Array (FPAA)?", "id": "Perangkat Analog Yang Dapat." },
  { "en": "Apa Itu Komputasi Stokastik?", "id": "Merepresentasikan Angka Sebagai Aliran." },
  { "en": "Apa Keuntungan Komputasi Stokastik?", "id": "Sirkuit Aritmetika Sederhana." },
  { "en": "Apa Itu Sinyal Biner?", "id": "Sinyal Dengan Dua Level." },
  { "en": "Apa Itu Sinyal Multi-Nilai?", "id": "Sinyal Dengan Lebih Dari." },
  { "en": "Apa Itu Logika Multi-Nilai?", "id": "Logika Yang Menggunakan." },
  { "en": "Apa Itu Gerbang Post?", "id": "Generalisasi Gerbang Logika." },
  { "en": "Apa Itu Logika Fuzzy?", "id": "Menangani Ketidakpastian." },
  { "en": "Apa Itu Keanggotaan Fuzzy?", "id": "Derajat Keanggotaan." },
  { "en": "Apa Itu Sistem Inferensi Fuzzy?", "id": "Sistem Berbasis Aturan." },
  { "en": "Apa Itu Mesin Inferensi?", "id": "Menerapkan Aturan Logis." },
  { "en": "Apa Itu Basis Pengetahuan?", "id": "Penyimpanan Fakta Dan Aturan." },
  { "en": "Apa Itu Sistem Pakar?", "id": "Meniru Pengetahuan Manusia Ahli." },
  { "en": "Apa Itu Logika Temporal?", "id": "Logika Untuk Bernalar Tentang Waktu." },
  { "en": "Apa Itu Komputasi Bio-terinspirasi?", "id": "Mengambil Inspirasi Dari Sistem Biologis." },
  { "en": "Apa Itu Algoritma Genetik?", "id": "Algoritma Optimisasi Berbasis Evolusi." },
  { "en": "Apa Itu Kromosom?", "id": "Representasi Solusi." },
  { "en": "Apa Itu Crossover?", "id": "Menggabungkan Dua Solusi." },
  { "en": "Apa Itu Mutasi?", "id": "Perubahan Acak Dalam Solusi." },
  { "en": "Apa Itu Seleksi?", "id": "Memilih Solusi Terbaik." },
  { "en": "Apa Itu Kecerdasan Kawanan?", "id": "Perilaku Kolektif." },
  { "en": "Apa Itu Optimisasi Koloni Semut?", "id": "Algoritma Terinspirasi Perilaku Semut." },
  { "en": "Apa Itu Optimisasi Kawanan Partikel?", "id": "Algoritma Terinspirasi Perilaku Kawanan." },
  { "en": "Apa Itu Sistem Imun Buatan?", "id": "Sistem Terinspirasi Sistem Imun." },
  { "en": "Apa Itu Kloning Seleksi?", "id": "Prinsip Dari Sistem Imun." },
  { "en": "Apa Itu Desain Logika Aritmetika?", "id": "Merancang Sirkuit Untuk Aritmetika." },
  { "en": "Apa Itu Penjumlah Paralel?", "id": "Menjumlahkan Semua Bit Secara Bersamaan." },
  { "en": "Apa Itu Penjumlah Serial?", "id": "Menjumlahkan Bit Demi Bit." },
  { "en": "Mana Yang Lebih Cepat: Paralel Atau Serial?", "id": "Penjumlah Paralel Jauh Lebih Cepat." },
  { "en": "Mana Yang Menggunakan Lebih Sedikit Perangkat Keras?", "id": "Penjumlah Serial." },
  { "en": "Apa Itu Propagasi Carry?", "id": "Proses Carry Bergerak." },
  { "en": "Apa Itu Logika Generate/Propagate Carry?", "id": "Dasar Dari Penjumlah Cepat." },
  { "en": "Apa Itu Sinyal Generate (G)?", "id": "Menghasilkan Carry Terlepas Dari Input." },
  { "en": "Apa Itu Sinyal Propagate (P)?", "id": "Meneruskan Carry Input." },
  { "en": "Apa Itu Unit Lookahead-Carry?", "id": "Sirkuit Yang Menghasilkan Sinyal." },
  { "en": "Apa Itu Penjumlah BCD?", "id": "Penjumlah Untuk Bilangan BCD." },
  { "en": "Apa Itu Koreksi Desimal?", "id": "Menambahkan Enam Setelah Penjumlahan." },
  { "en": "Apa Itu Pengganda Array?", "id": "Nama Lain Array Multiplier." },
  { "en": "Apa Itu Penjumlah Parsial?", "id": "Produk Antara Multiplikan Dan." },
  { "en": "Apa Itu Pohon Penjumlah?", "id": "Struktur Untuk Menjumlahkan Produk." },
  { "en": "Apa Itu Pengganda Booth?", "id": "Mengurangi Jumlah Produk Parsial." },
  { "en": "Apa Itu Pengkodean Booth?", "id": "Mengkodekan Pengganda." },
  { "en": "Apa Itu Pembagian Biner?", "id": "Proses Pembagian." },
  { "en": "Apa Itu Dividen?", "id": "Bilangan Yang Dibagi." },
  { "en": "Apa Itu Divisor?", "id": "Bilangan Pembagi." },
  { "en": "Apa Itu Kuosien?", "id": "Hasil Dari Pembagian." },
  { "en": "Apa Itu Sisa?", "id": "Sisa Dari Pembagian." },
  { "en": "Apa Itu Algoritma Pembagian Pergeseran?", "id": "Algoritma Dasar." },
  { "en": "Apa Itu Pembagian SRT?", "id": "Algoritma Pembagian Cepat." },
  { "en": "Apa Itu Representasi Titik-Mengambang?", "id": "Nama Lain Floating-Point." },
  { "en": "Apa Itu Penjumlahan Floating-Point?", "id": "Menyelaraskan Eksponen, Menjumlahkan." },
  { "en": "Apa Itu Perkalian Floating-Point?", "id": "Mengalikan Mantisa, Menjumlahkan." },
  { "en": "Apa Itu Normalisasi Ulang?", "id": "Menyesuaikan Hasil Kembali." },
  { "en": "Apa Itu Denormalisasi?", "id": "Representasi Bilangan Sangat Kecil." },
  { "en": "Apa Itu Gradual Underflow?", "id": "Kehilangan Presisi Secara Bertahap." },
  { "en": "Apa Itu Not a Number (NaN)?", "id": "Hasil Tidak Terdefinisi." },
  { "en": "Apa Itu Quiet NaN?", "id": "Menyebar Melalui Perhitungan." },
  { "en": "Apa Itu Signaling NaN?", "id": "Menyebabkan Pengecualian." },
  { "en": "Apa Itu Pengecualian?", "id": "Peristiwa Yang Mengganggu." },
  { "en": "Apa Itu Perangkat Keras DSP (Digital Signal Processor)?", "id": "Dioptimalkan Untuk Operasi DSP." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Memori Program Dan Data." },
  { "en": "Apa Itu Addressing Sirkular?", "id": "Mode Pengalamatan Untuk Buffer." },
  { "en": "Apa Itu Bit-Reversed Addressing?", "id": "Mode Pengalamatan Untuk FFT." },
  { "en": "Apa Itu Instruksi SIMD (Single Instruction, Multiple Data)?", "id": "Operasi Paralel Pada Data." },
  { "en": "Apa Itu Pemrosesan Vektor?", "id": "Operasi Pada Array." },
  { "en": "Apa Itu Saturasi Aritmetika?", "id": "Membatasi Hasil." },
  { "en": "Apa Itu Pengalamatan Tidak Langsung?", "id": "Register Berisi Alamat." },
  { "en": "Apa Itu Zero-Overhead Looping?", "id": "Loop Tanpa Penalti Siklus." },
  { "en": "Apa Itu Perangkat Lunak?", "id": "Program Dan Data." },
  { "en": "Apa Itu Perangkat Keras?", "id": "Komponen Fisik." },
  { "en": "Apa Itu Antarmuka Perangkat Keras/Lunak?", "id": "Batas Antara Perangkat Keras." },
  { "en": "Apa Itu Set Instruksi?", "id": "Antarmuka Perangkat Keras/Lunak." },
  { "en": "Apa Itu Bahasa Mesin?", "id": "Set Instruksi Dalam Biner." },
  { "en": "Apa Itu Bahasa Assembly?", "id": "Representasi Simbolik." },
  { "en": "Apa Itu Assembler?", "id": "Menerjemahkan Assembly." },
  { "en": "Apa Itu Linker?", "id": "Menggabungkan File Objek." },
  { "en": "Apa Itu Loader?", "id": "Memuat Program Ke Memori." },
  { "en": "Apa Itu Kompiler?", "id": "Menerjemahkan Bahasa." },
  { "en": "Apa Itu Interpreter?", "id": "Mengeksekusi Bahasa." },
  { "en": "Apa Itu Sistem Operasi?", "id": "Mengelola Sumber Daya." },
  { "en": "Apa Itu Kernel?", "id": "Inti Sistem Operasi." },
  { "en": "Apa Itu Proses?", "id": "Program Dalam Eksekusi." },
  { "en": "Apa Itu Thread?", "id": "Unit Eksekusi." },
  { "en": "Apa Itu Multitasking?", "id": "Menjalankan Beberapa Proses." },
  { "en": "Apa Itu Multithreading?", "id": "Menjalankan Beberapa Thread." },
  { "en": "Apa Itu Penjadwalan?", "id": "Memutuskan Proses Mana." },
  { "en": "Apa Itu Preemptive Multitasking?", "id": "OS Dapat Menginterupsi Proses." },
  { "en": "Apa Itu Cooperative Multitasking?", "id": "Proses Menyerahkan Kontrol." },
  { "en": "Apa Itu Panggilan Sistem?", "id": "Antarmuka Ke Kernel." },
  { "en": "Apa Itu Mode Pengguna?", "id": "Mode Eksekusi Terbatas." },
  { "en": "Apa Itu Mode Kernel?", "id": "Mode Eksekusi Istimewa." },
  { "en": "Apa Itu Proteksi Memori?", "id": "Mencegah Proses Mengganggu." },
  { "en": "Apa Itu Memori Virtual?", "id": "Memberi Setiap Proses." },
  { "en": "Apa Itu Paging?", "id": "Membagi Memori." },
  { "en": "Apa Itu Page Fault?", "id": "Halaman Tidak Ada." },
  { "en": "Apa Itu Swapping?", "id": "Memindahkan Halaman." },
  { "en": "Apa Itu Driver Perangkat?", "id": "Perangkat Lunak Untuk Kontrol." },
  { "en": "Apa Itu Interupsi?", "id": "Sinyal Dari Perangkat Keras." },
  { "en": "Apa Itu Penangan Interupsi?", "id": "Kode Untuk Merespons." },
  { "en": "Apa Itu Direct Memory Access (DMA)?", "id": "Transfer Tanpa CPU." },
  { "en": "Apa Itu Buffer?", "id": "Area Penyimpanan Sementara." },
  { "en": "Apa Itu Cache?", "id": "Penyimpanan Cepat." },
  { "en": "Apa Itu Sistem File?", "id": "Mengorganisir File." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Menghubungkan Komputer." },
  { "en": "Apa Itu Protokol Jaringan?", "id": "Aturan Komunikasi." },
  { "en": "Apa Itu TCP/IP?", "id": "Rangkaian Protokol Internet." },
  { "en": "Apa Itu Ethernet?", "id": "Teknologi Jaringan Area Lokal." },
  { "en": "Apa Itu Internet?", "id": "Jaringan Global Komputer." },
  { "en": "Apa Itu Arsitektur Komputer?", "id": "Struktur Fungsional Sistem Komputer." },
  { "en": "Apa Itu Set Instruksi?", "id": "Antarmuka Perangkat Keras/Lunak." },
  { "en": "Apa Itu Mikroarsitektur?", "id": "Implementasi Dari Set Instruksi." },
  { "en": "Apa Itu Pipelining?", "id": "Teknik Tumpang Tindih Eksekusi." },
  { "en": "Apa Itu Paralelisme?", "id": "Melakukan Banyak Hal Sekaligus." },
  { "en": "Apa Itu Sirkuit Terpadu?", "id": "Chip Semikonduktor." },
  { "en": "Apa Itu Transistor?", "id": "Saklar Elektronik Dasar." },
  { "en": "Apa Itu Gerbang Logika?", "id": "Menerapkan Operasi Boolean." },
  { "en": "Apa Itu Logika Boolean?", "id": "Matematika Untuk Logika." },
  { "en": "Apa Itu Sistem Biner?", "id": "Sistem Berbasis Angka 0." },
  { "en": "Apa Itu Bit?", "id": "Digit Biner." },
  { "en": "Apa Itu Byte?", "id": "Delapan Bit." },
  { "en": "Apa Itu Word?", "id": "Ukuran Data Alami Prosesor." },
  { "en": "Apa Itu Memori?", "id": "Penyimpanan Untuk Data." },
  { "en": "Apa Itu RAM (Random-Access Memory)?", "id": "Memori Volatil." },
  { "en": "Apa Itu ROM (Read-Only Memory)?", "id": "Memori Non-Volatil." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Di ROM." },
  { "en": "Apa Itu Sistem Operasi?", "id": "Mengelola Perangkat Keras." },
  { "en": "Apa Itu Aplikasi?", "id": "Program Untuk Pengguna." },
  { "en": "Apa Itu Desain Digital?", "id": "Merancang Sirkuit Digital." },
  { "en": "Apa Itu Logika?", "id": "Ilmu Penalaran." },
  { "en": "Apa Itu Sirkuit?", "id": "Jalur Untuk Arus Listrik." },
  { "en": "Apa Itu Analog?", "id": "Sinyal Dengan Nilai Kontinu." },
  { "en": "Apa Itu Digital?", "id": "Sinyal Dengan Nilai Diskrit." },
  { "en": "Apa Itu Konversi?", "id": "Mengubah Dari Satu Bentuk." },
  { "en": "Apa Itu ADC (Analog-to-Digital Converter)?", "id": "Mengubah Analog Ke Digital." },
  { "en": "Apa Itu DAC (Digital-to-Analog Converter)?", "id": "Mengubah Digital Ke Analog." },
  { "en": "Apa Itu Sinyal?", "id": "Fungsi Yang Membawa Informasi." },
  { "en": "Apa Itu Sistem?", "id": "Entitas Yang Memproses Sinyal." },
  { "en": "Apa Itu Umpan Balik?", "id": "Output Mempengaruhi Input." },
  { "en": "Apa Itu Sistem Kontrol?", "id": "Sistem Dengan Umpan Balik." },
  { "en": "Apa Itu Stabilitas?", "id": "Kemampuan Sistem Untuk Tetap." },
  { "en": "Apa Itu Osilasi?", "id": "Fluktuasi Periodik." },
  { "en": "Apa Itu Resonansi?", "id": "Osilasi Amplitudo Besar." },
  { "en": "Apa Itu Filter?", "id": "Sistem Yang Memodifikasi Spektrum." },
  { "en": "Apa Itu Spektrum?", "id": "Representasi Frekuensi." },
  { "en": "Apa Itu Frekuensi?", "id": "Laju Perulangan." },
  { "en": "Apa Itu Periode?", "id": "Waktu Untuk Satu Siklus." },
  { "en": "Apa Itu Amplitudo?", "id": "Besar Sinyal." },
  { "en": "Apa Itu Fasa?", "id": "Posisi Relatif Dalam Waktu." },
  { "en": "Apa Itu Gelombang Sinus?", "id": "Bentuk Gelombang Periodik Dasar." },
  { "en": "Apa Itu Gelombang Kotak?", "id": "Gelombang Dengan Transisi Tajam." },
  { "en": "Apa Itu Gelombang Segitiga?", "id": "Gelombang Dengan Lereng Linier." },
  { "en": "Apa Itu Deret Fourier?", "id": "Mendekomposisi Sinyal Periodik." },
  { "en": "Apa Itu Harmonik?", "id": "Komponen Frekuensi Kelipatan." },
  { "en": "Apa Itu Listrik?", "id": "Fenomena Yang Terkait Muatan." },
  { "en": "Apa Itu Arus?", "id": "Aliran Muatan Listrik." },
  { "en": "Apa Itu Tegangan?", "id": "Perbedaan Potensial Listrik." },
  { "en": "Apa Itu Resistansi?", "id": "Hambatan Terhadap Aliran Arus." },
  { "en": "Apa Itu Hukum Ohm?", "id": "Menghubungkan Tegangan, Arus, Resistansi." },
  { "en": "Apa Itu Daya?", "id": "Laju Energi." },
  { "en": "Apa Itu Energi?", "id": "Kemampuan Untuk Melakukan Kerja." },
  { "en": "Apa Itu Konduktor?", "id": "Bahan Yang Menghantarkan Listrik." },
  { "en": "Apa Itu Isolator?", "id": "Bahan Yang Tidak Menghantarkan." },
  { "en": "Apa Itu Semikonduktor?", "id": "Bahan Di Antara Konduktor." },
  { "en": "Apa Itu Magnetisme?", "id": "Fenomena Fisik." },
  { "en": "Apa Itu Medan Magnet?", "id": "Medan Yang Dihasilkan." },
  { "en": "Apa Itu Elektromagnetisme?", "id": "Interaksi Antara Listrik Dan." },
  { "en": "Apa Itu Persamaan Maxwell?", "id": "Dasar Dari Elektromagnetisme." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Perambatan Medan." },
  { "en": "Apa Itu Cahaya?", "id": "Bentuk Gelombang Elektromagnetik." },
  { "en": "Apa Itu Foton?", "id": "Partikel Cahaya." },
  { "en": "Apa Itu Optik?", "id": "Studi Cahaya." },
  { "en": "Apa Itu Lensa?", "id": "Komponen Untuk Memfokuskan." },
  { "en": "Apa Itu Cermin?", "id": "Permukaan Yang Memantulkan." },
  { "en": "Apa Itu Prisma?", "id": "Memisahkan Cahaya." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren." },
  { "en": "Apa Itu LED (Light-Emitting Diode)?", "id": "Memancarkan Cahaya." },
  { "en": "Apa Itu Fotodetektor?", "id": "Mendeteksi Cahaya." },
  { "en": "Apa Itu Serat Optik?", "id": "Memandu Cahaya." },
  { "en": "Apa Itu Komunikasi?", "id": "Transmisi Informasi." },
  { "en": "Apa Itu Informasi?", "id": "Sesuatu Yang Mengurangi." },
  { "en": "Apa Itu Teori Informasi?", "id": "Studi Kuantifikasi." },
  { "en": "Apa Itu Entropi?", "id": "Ukuran Ketidakpastian." },
  { "en": "Apa Itu Pengkodean?", "id": "Mengubah Informasi." },
  { "en": "Apa Itu Kompresi?", "id": "Mengurangi Ukuran Data." },
  { "en": "Apa Itu Kriptografi?", "id": "Mengamankan Komunikasi." },
  { "en": "Apa Itu Jaringan?", "id": "Kumpulan Entitas." },
  { "en": "Apa Itu Komputer?", "id": "Mesin Yang Dapat Diprogram." },
  { "en": "Apa Itu Pemrograman?", "id": "Menulis Instruksi." },
  { "en": "Apa Itu Algoritma?", "id": "Urutan Langkah." },
  { "en": "Apa Itu Struktur Data?", "id": "Cara Mengorganisir Data." },
  { "en": "Apa Itu Array?", "id": "Kumpulan Elemen." },
  { "en": "Apa Itu Daftar Tertaut (Linked List)?", "id": "Kumpulan Elemen." },
  { "en": "Apa Itu Tumpukan (Stack)?", "id": "Struktur Data LIFO." },
  { "en": "Apa Itu Antrian (Queue)?", "id": "Struktur Data FIFO." },
  { "en": "Apa Itu Pohon?", "id": "Struktur Data Hirarkis." },
  { "en": "Apa Itu Graf?", "id": "Kumpulan Simpul Dan Tepi." },
  { "en": "Apa Itu Komputasi?", "id": "Proses Perhitungan." },
  { "en": "Apa Itu Teori Komputasi?", "id": "Mempelajari Apa Yang Dapat." },
  { "en": "Apa Itu Otomata?", "id": "Model Abstrak Mesin." },
  { "en": "Apa Itu Bahasa Formal?", "id": "Himpunan String." },
  { "en": "Apa Itu Tata Bahasa?", "id": "Aturan Untuk Menghasilkan." },
  { "en": "Apa Itu Hirarki Chomsky?", "id": "Klasifikasi Tata Bahasa." },
  { "en": "Apa Itu Mesin Turing?", "id": "Model Komputasi Universal." }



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
