import React, { useState } from "react";

// Hijau Sehat - Single-file React component
// Usage: Put this file in a React + Tailwind project (e.g. Vite or Create React App)
// - If using Vite: replace src/App.jsx with this file
// - Ensure Tailwind CSS is configured in the project for styling

export default function App() {
  const initialProducts = [
    { id: 1, name: "Bayam Segar", price: 8000, unit: "ikat", stock: 24, desc: "Bayam muda, organik", img: "" },
    { id: 2, name: "Kangkung", price: 7000, unit: "ikat", stock: 30, desc: "Kangkung hijau dan renyah", img: "" },
    { id: 3, name: "Wortel", price: 12000, unit: "kg", stock: 15, desc: "Wortel lokal, manis", img: "" },
    { id: 4, name: "Tomat", price: 9000, unit: "kg", stock: 20, desc: "Tomat segar untuk salad", img: "" },
    { id: 5, name: "Selada", price: 10000, unit: "buah", stock: 18, desc: "Selada crunchy untuk salad", img: "" }
  ];

  const [products] = useState(initialProducts);
  const [cart, setCart] = useState([]);
  const [query, setQuery] = useState("");
  const [minPrice, setMinPrice] = useState(0);
  const [maxPrice, setMaxPrice] = useState(9999999);

  function addToCart(product) {
    setCart((c) => {
      const found = c.find((i) => i.id === product.id);
      if (found) {
        return c.map((i) => (i.id === product.id ? { ...i, qty: Math.min(i.qty + 1, product.stock) } : i));
      }
      return [...c, { ...product, qty: 1 }];
    });
  }

  function changeQty(id, qty) {
    setCart((c) => c.map((i) => (i.id === id ? { ...i, qty: Math.max(1, qty) } : i)));
  }

  function removeFromCart(id) {
    setCart((c) => c.filter((i) => i.id !== id));
  }

  function clearCart() {
    setCart([]);
  }

  function total() {
    return cart.reduce((s, i) => s + i.price * i.qty, 0);
  }

  function formatIDR(n) {
    return n.toLocaleString("id-ID");
  }

  function exportOrder() {
    const data = {
      date: new Date().toISOString(),
      items: cart.map(({ id, name, qty, price, unit }) => ({ id, name, qty, price, unit })),
      total: total()
    };
    const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "order-hijau-sehat.json";
    a.click();
    URL.revokeObjectURL(url);
  }

  const filtered = products.filter((p) => {
    const q = query.trim().toLowerCase();
    const okQuery = !q || p.name.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q);
    const okPrice = p.price >= minPrice && p.price <= maxPrice;
    return okQuery && okPrice;
  });

  return (
    <div className="min-h-screen bg-green-50 text-gray-800">
      <header className="bg-gradient-to-r from-green-600 to-green-400 text-white p-6">
        <div className="max-w-6xl mx-auto flex items-center justify-between">
          <div>
            <h1 className="text-3xl font-extrabold">HIJAU SEHAT</h1>
            <p className="text-sm opacity-90">Sayuran segar langsung dari petani — pesan mudah, sehat, hemat.</p>
          </div>
          <div className="flex items-center gap-4">
            <div className="text-right">
              <div className="text-xs">Keranjang</div>
              <div className="font-semibold text-lg">{cart.length} item</div>
            </div>
            <button onClick={exportOrder} className="px-3 py-2 bg-white/30 rounded-lg text-white text-sm hover:bg-white/40">Export Order</button>
          </div>
        </div>
      </header>

      <main className="max-w-6xl mx-auto p-6 grid grid-cols-1 md:grid-cols-4 gap-6">
        {/* Left / Products */}
        <section className="md:col-span-3">
          <div className="flex flex-col md:flex-row md:items-center gap-4 mb-4">
            <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Cari sayuran..." className="flex-1 p-3 rounded-lg border" />
            <div className="flex gap-2">
              <input type="number" value={minPrice} onChange={(e) => setMinPrice(Number(e.target.value)||0)} placeholder="Min harga" className="p-2 rounded-lg border w-28" />
              <input type="number" value={maxPrice} onChange={(e) => setMaxPrice(Number(e.target.value)||9999999)} placeholder="Max harga" className="p-2 rounded-lg border w-28" />
              <button onClick={() => { setQuery(""); setMinPrice(0); setMaxPrice(9999999); }} className="px-3 py-2 bg-red-500 text-white rounded-lg">Reset</button>
            </div>
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 gap-4">
            {filtered.map((p) => (
              <article key={p.id} className="bg-white rounded-2xl p-4 shadow-sm">
                <div className="flex gap-4">
                  <div className="w-28 h-28 bg-green-100 rounded-lg flex items-center justify-center text-sm">Gambar
                  </div>
                  <div className="flex-1">
                    <h3 className="font-semibold text-lg">{p.name}</h3>
                    <p className="text-sm opacity-80">{p.desc}</p>
                    <div className="mt-2 flex items-center justify-between">
                      <div>
                        <div className="text-sm">Harga / {p.unit}</div>
                        <div className="text-xl font-bold">Rp {formatIDR(p.price)}</div>
                      </div>
                      <div className="text-right">
                        <div className="text-sm">Stok: {p.stock}</div>
                        <button onClick={() => addToCart(p)} className="mt-2 px-3 py-2 rounded-lg bg-green-600 text-white">Tambah</button>
                      </div>
                    </div>
                  </div>
                </div>
              </article>
            ))}
          </div>

          {filtered.length === 0 && (
            <div className="mt-6 p-6 bg-yellow-50 border border-yellow-200 rounded-lg">Tidak ada produk yang cocok dengan pencarian Anda.</div>
          )}
        </section>

        {/* Right / Cart */}
        <aside className="bg-white rounded-2xl p-4 shadow-md">
          <h2 className="text-lg font-semibold mb-3">Ringkasan Pesanan</h2>
          <div className="space-y-3 max-h-64 overflow-auto">
            {cart.length === 0 && <div className="text-sm opacity-80">Keranjang kosong. Tambahkan sayuran Anda.</div>}
            {cart.map((it) => (
              <div key={it.id} className="flex items-center justify-between gap-3 border-b pb-2">
                <div className="flex-1">
                  <div className="font-medium">{it.name}</div>
                  <div className="text-xs opacity-80">Rp {formatIDR(it.price)} / {it.unit}</div>
                </div>
                <div className="flex items-center gap-2">
                  <input type="number" value={it.qty} onChange={(e) => changeQty(it.id, Number(e.target.value)||1)} className="w-16 p-1 rounded-md border text-center" />
                  <div className="text-sm font-semibold">Rp {formatIDR(it.price * it.qty)}</div>
                  <button onClick={() => removeFromCart(it.id)} className="px-2 py-1 rounded-md text-sm border">Hapus</button>
                </div>
              </div>
            ))}
          </div>

          <div className="mt-4 border-t pt-4">
            <div className="flex items-center justify-between">
              <div className="text-sm opacity-80">Total</div>
              <div className="text-xl font-bold">Rp {formatIDR(total())}</div>
            </div>

            <div className="mt-4 flex gap-2">
              <button onClick={clearCart} className="flex-1 px-4 py-2 rounded-lg border">Kosongkan</button>
              <button onClick={() => alert('Simulasi checkout: data akan diekspor sebagai file JSON.')} className="px-4 py-2 rounded-lg bg-green-600 text-white">Checkout</button>
            </div>

            <div className="mt-3 text-xs opacity-80">Lanjutkan dengan tombol Checkout untuk mengekspor pesanan sebagai file; integrasi pembayaran dapat ditambahkan pada tahap deployment.</div>
          </div>
        </aside>
      </main>

      <footer className="bg-white/60 py-6 mt-6">
        <div className="max-w-6xl mx-auto text-center text-sm opacity-80">© {new Date().getFullYear()} HIJAU SEHAT — Penjualan sayuran segar. Kontak: +62 812-3456-7890</div>
      </footer>
    </div>
  );
}
