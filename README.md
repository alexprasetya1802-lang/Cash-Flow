# Cash-Flow
Cash Flow
const express = require('express');
const app = express();
const sqlite3 = require('sqlite3').verbose();
const db = new sqlite3.Database('./database.db');

app.use(express.json());
app.use(express.static('public'));

// Buat tabel tempat
db.run(`CREATE TABLE IF NOT EXISTS tempat (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nama TEXT,
    jumlah INTEGER
)`);

// API: Ambil semua tempat
app.get('/api/tempat', (req, res) => {
    db.all("SELECT * FROM tempat", [], (err, rows) => {
        if(err) return res.status(500).send(err.message);
        res.json(rows);
    });
});

// API: Tambah tempat
app.post('/api/tempat', (req, res) => {
    const { nama, jumlah } = req.body;
    db.run("INSERT INTO tempat (nama, jumlah) VALUES (?, ?)", [nama, jumlah], function(err){
        if(err) return res.status(500).send(err.message);
        res.json({ id: this.lastID, nama, jumlah });
    });
});

// API: Edit tempat
app.put('/api/tempat/:id', (req, res) => {
    const { id } = req.params;
    const { nama, jumlah } = req.body;
    db.run("UPDATE tempat SET nama=?, jumlah=? WHERE id=?", [nama, jumlah, id], function(err){
        if(err) return res.status(500).send(err.message);
        res.json({ id, nama, jumlah });
    });
});

// API: Hapus tempat
app.delete('/api/tempat/:id', (req, res) => {
    const { id } = req.params;
    db.run("DELETE FROM tempat WHERE id=?", [id], function(err){
        if(err) return res.status(500).send(err.message);
        res.json({ success: true });
    });
});

app.listen(3000, () => console.log("Server berjalan di http://localhost:3000"));
