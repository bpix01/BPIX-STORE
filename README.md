<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>BPIX Store - Jual Beli Robux Terpercaya</title>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect } = React;

    const ShoppingCart = ({ size = 24 }) => (
      <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" aria-hidden="true">
        <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
        <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>
      </svg>
    );

    const MessageCircle = ({ size = 24 }) => (
      <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" aria-hidden="true">
        <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/>
      </svg>
    );

    const Check = ({ size = 24 }) => (
      <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" aria-hidden="true">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
    );

    const AlertCircle = ({ size = 24 }) => (
      <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" aria-hidden="true">
        <circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>
      </svg>
    );

    function RobuxShop() {
      // ===== KONFIGURASI - GANTI DI SINI =====
      const PRICE_PER_ROBUX = 130;
      const WHATSAPP_NUMBER = '6289824346000'; // NOMOR WA tanpa + (ubah jika perlu)
      const LOCALSTORAGE_KEY = 'bpix_orders_v1';
      const MIN_ROBUX = 100;
      // ========================================

      const [orders, setOrders] = useState([]);
      const [username, setUsername] = useState('');
      const [robuxAmount, setRobuxAmount] = useState(0);
      const [message, setMessage] = useState('');
      const [messageType, setMessageType] = useState(''); // 'success' | 'error' | ''
      const [showMessage, setShowMessage] = useState(false);
      const [userProfile, setUserProfile] = useState(null);
      const [searchLoading, setSearchLoading] = useState(false);
      const [searchError, setSearchError] = useState('');
      const [payLoading, setPayLoading] = useState(false);

      useEffect(() => {
        // Load orders from localStorage
        try {
          const raw = localStorage.getItem(LOCALSTORAGE_KEY);
          if (raw) {
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) setOrders(parsed);
          }
        } catch (err) {
          console.error('Gagal membaca orders dari localStorage', err);
        }
      }, []);

      useEffect(() => {
        // persist orders
        try {
          localStorage.setItem(LOCALSTORAGE_KEY, JSON.stringify(orders));
        } catch (err) {
          console.error('Gagal menyimpan orders ke localStorage', err);
        }
      }, [orders]);

      const totalPrice = Math.max(0, (parseInt(robuxAmount, 10) || 0) * PRICE_PER_ROBUX);

      const showTimedMessage = (text, type = 'success', ms = 3500) => {
        setMessage(text);
        setMessageType(type);
        setShowMessage(true);
        setTimeout(() => setShowMessage(false), ms);
      };

      const handleSearchUsername = async () => {
        const name = username.trim();
        if (!name) {
          setSearchError('Username harus diisi!');
          setUserProfile(null);
          return;
        }

        setSearchLoading(true);
        setSearchError('');
        setUserProfile(null);

        try {
          const userRes = await fetch('https://users.roblox.com/v1/usernames/users', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ usernames: [name], excludeBannedUsers: false })
          });

          if (!userRes.ok) {
            const statusText = `Gagal mencari username (status ${userRes.status})`;
            setSearchError(statusText);
            setUserProfile(null);
            return;
          }

          const userData = await userRes.json();

          if (userData.data && userData.data.length > 0) {
            const user = userData.data[0];

            // get avatar
            const avatarRes = await fetch(`https://thumbnails.roblox.com/v1/users/avatar-headshot?userIds=${user.id}&size=150x150&format=Png&isCircular=false`);
            let avatarUrl = `https://ui-avatars.com/api/?name=${encodeURIComponent(user.displayName)}&size=150&background=3B82F6&color=fff&bold=true`;
            if (avatarRes.ok) {
              const avatarData = await avatarRes.json();
              if (avatarData.data && avatarData.data.length > 0 && avatarData.data[0].imageUrl) {
                avatarUrl = avatarData.data[0].imageUrl;
              }
            }

            setUserProfile({
              id: user.id,
              name: user.name,
              displayName: user.displayName || user.name,
              avatar: avatarUrl
            });
            setSearchError('');
          } else {
            setSearchError('Username tidak ditemukan');
            setUserProfile(null);
          }
        } catch (err) {
          console.error(err);
          setSearchError('Terjadi error saat mencari username. Coba lagi.');
          setUserProfile(null);
        } finally {
          setSearchLoading(false);
        }
      };

      const safeOpenNewTab = (url) => {
        // create anchor with rel="noopener noreferrer" and click it
        try {
          const a = document.createElement('a');
          a.href = url;
          a.target = '_blank';
          a.rel = 'noopener noreferrer';
          // For some browsers, add to DOM before click
          a.style.display = 'none';
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
        } catch (err) {
          // fallback
          window.open(url, '_blank', 'noopener,noreferrer');
        }
      };

      const handleWhatsappPayment = async (e) => {
        if (e && e.preventDefault) e.preventDefault();

        if (payLoading) return; // prevent double submit

        const name = username.trim();
        const amount = Math.max(0, parseInt(robuxAmount, 10) || 0);

        if (!name) {
          showTimedMessage('Username Roblox harus diisi!', 'error', 3000);
          return;
        }
        if (amount < MIN_ROBUX) {
          showTimedMessage(`Jumlah Robux minimum ${MIN_ROBUX}!`, 'error', 3000);
          return;
        }

        // Confirm
        const confirmText = `Konfirmasi:\n\nUsername: ${name}\nRobux: ${amount}\nTotal: Rp ${totalPrice.toLocaleString('id-ID')}\n\nLanjutkan ke WhatsApp?`;
        if (!window.confirm(confirmText)) return;

        setPayLoading(true);

        try {
          const pesan = `Halo BPIX! Saya ingin membeli:%0A%0A👤 Username: ${name}%0A🎮 Robux: ${amount}%0A💰 Total: Rp ${totalPrice.toLocaleString('id-ID')}%0A%0ATerima kasih!`;

          const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${pesan}`;

          // open safely
          safeOpenNewTab(waUrl);

          // append order to history
          const newOrder = {
            id: Date.now(),
            username: name,
            displayName: userProfile?.displayName || name,
            avatar: userProfile?.avatar || '',
            robux: amount,
            price: totalPrice,
            time: new Date().toLocaleTimeString('id-ID'),
            status: 'Menunggu Pembayaran'
          };

          setOrders(prev => [newOrder, ...prev]);

          showTimedMessage('Order dibuat! Chat WhatsApp sudah terbuka', 'success', 4000);

          // reset form
          setUsername('');
          setUserProfile(null);
          setRobuxAmount(0);
        } catch (err) {
          console.error(err);
          showTimedMessage('Gagal membuka WhatsApp. Coba lagi.', 'error', 3500);
        } finally {
          setPayLoading(false);
        }
      };

      const handlePayment = (orderId) => {
        setOrders(prev => prev.map(order =>
          order.id === orderId ? { ...order, status: 'Dibayar ✓' } : order
        ));
        showTimedMessage('Status order diperbarui menjadi Dibayar', 'success', 2500);
      };

      const clearOrders = () => {
        if (!window.confirm('Hapus semua riwayat pesanan?')) return;
        setOrders([]);
        showTimedMessage('Riwayat pesanan dihapus', 'success', 2000);
      };

      return (
        <div className="min-h-screen bg-gradient-to-br from-blue-600 via-blue-500 to-blue-700 p-4">
          <div className="max-w-4xl mx-auto">
            <div className="text-center text-white mb-8 mt-6">
              <h1 className="text-4xl font-bold mb-2 flex items-center justify-center gap-2">
                <ShoppingCart size={40} /> BPIX
              </h1>
              <p className="text-blue-100">Jual Beli Robux Terpercaya</p>
            </div>

            {showMessage && (
              <div role="status" aria-live="polite"
                   className={`mb-6 p-4 rounded-lg text-white flex items-center gap-2 ${messageType === 'error' ? 'bg-red-500' : 'bg-green-500'}`}>
                {messageType === 'error' ? <AlertCircle size={20} /> : <Check size={20} />}
                <span>{message}</span>
              </div>
            )}

            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              <div className="lg:col-span-2">
                <div className="bg-white rounded-xl shadow-lg p-8">
                  <h2 className="text-2xl font-bold text-gray-800 mb-6">Pesan Robux BPIX</h2>

                  <form onSubmit={handleWhatsappPayment} className="space-y-4 mb-6" aria-label="Form pemesanan robux">
                    <div>
                      <label className="block text-gray-700 font-semibold mb-2">Username Roblox</label>
                      <div className="flex gap-2 mb-3">
                        <input
                          type="text"
                          value={username}
                          onChange={(e) => setUsername(e.target.value)}
                          onKeyDown={(e) => { if (e.key === 'Enter') { e.preventDefault(); handleSearchUsername(); } }}
                          placeholder="Cari username Roblox"
                          aria-label="Username Roblox"
                          className="flex-1 px-4 py-2 border-2 border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-400"
                        />
                        <button
                          type="button"
                          onClick={handleSearchUsername}
                          disabled={searchLoading || !username.trim()}
                          aria-label="Cari username"
                          title="Cari username"
                          className="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg font-semibold disabled:bg-gray-400 transition-colors">
                          {searchLoading ? 'Mencari...' : 'Cari'}
                        </button>
                      </div>
                      {searchError && <p className="text-red-500 text-sm mb-3" role="alert">{searchError}</p>}
                      {userProfile && (
                        <div className="bg-blue-50 p-4 rounded-lg border-2 border-blue-200 mb-4">
                          <div className="flex items-center gap-3">
                            <img
                              src={userProfile.avatar}
                              alt={userProfile.displayName}
                              className="w-16 h-16 rounded-lg border-2 border-blue-400"
                              onError={(e) => { e.currentTarget.src = `https://ui-avatars.com/api/?name=${encodeURIComponent(userProfile.displayName)}&size=150&background=3B82F6&color=fff&bold=true`; }}
                              loading="lazy"
                            />
                            <div>
                              <p className="font-bold text-gray-800">{userProfile.displayName}</p>
                              <p className="text-sm text-gray-600">@{userProfile.name}</p>
                              <p className="text-xs text-green-600 mt-1">✓ User ditemukan</p>
                            </div>
                          </div>
                        </div>
                      )}
                    </div>

                    <div>
                      <label className="block text-gray-700 font-semibold mb-2">Jumlah Robux</label>
                      <input
                        type="number"
                        min={0}
                        step={50}
                        value={robuxAmount}
                        onChange={(e) => {
                          // ensure number and non-negative
                          const val = parseInt(e.target.value, 10);
                          setRobuxAmount(Number.isNaN(val) ? 0 : Math.max(0, val));
                        }}
                        placeholder={`Masukkan jumlah robux (min. ${MIN_ROBUX})`}
                        aria-label="Jumlah Robux"
                        className="w-full px-4 py-2 border-2 border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-400"
                      />
                      <p className="text-sm text-gray-600 mt-1">Harga: Rp {PRICE_PER_ROBUX.toLocaleString('id-ID')} per Robux • Minimum {MIN_ROBUX} Robux</p>
                      <div className="grid grid-cols-4 gap-2 mt-3">
                        {[100, 200, 500, 1000].map(amount => (
                          <button
                            key={amount}
                            type="button"
                            onClick={() => setRobuxAmount(amount)}
                            className={`py-2 px-3 rounded-lg font-semibold text-sm transition-all focus:outline-none focus:ring-2 focus:ring-blue-400 ${robuxAmount === amount ? 'bg-blue-600 text-white shadow-lg' : 'bg-gray-100 text-gray-700 hover:bg-gray-200'}`}
                            aria-pressed={robuxAmount === amount}
                          >
                            {amount}
                          </button>
                        ))}
                      </div>
                    </div>

                    <div className="bg-blue-50 p-4 rounded-lg border-2 border-blue-200">
                      <p className="text-gray-700 font-semibold mb-2">Ringkasan Pesanan:</p>
                      <div className="space-y-1 text-sm">
                        <p>Robux: <span className="font-bold text-lg text-blue-600">{robuxAmount}</span></p>
                        <p>Harga per Robux: Rp {PRICE_PER_ROBUX.toLocaleString('id-ID')}</p>
                        <p className="border-t-2 border-blue-200 pt-2 mt-2">
                          Total: <span className="font-bold text-2xl text-blue-600">Rp {totalPrice.toLocaleString('id-ID')}</span>
                        </p>
                      </div>
                    </div>

                    <button
                      type="submit"
                      disabled={payLoading || !username.trim() || (parseInt(robuxAmount, 10) || 0) < MIN_ROBUX}
                      aria-label="Bayar via WhatsApp"
                      title="Bayar via WhatsApp"
                      className={`w-full ${payLoading || !username.trim() || (parseInt(robuxAmount,10)||0) < MIN_ROBUX ? 'bg-gray-400 cursor-not-allowed' : 'bg-green-600 hover:bg-green-700'} text-white font-bold py-3 rounded-lg transition-colors flex items-center justify-center gap-2`}
                    >
                      {payLoading ? 'Membuka WhatsApp...' : <><MessageCircle size={20} /> Bayar via WhatsApp</>}
                    </button>
                  </form>
                </div>
              </div>

              <div>
                <div className="bg-white rounded-xl shadow-lg p-6 sticky top-4">
                  <h3 className="text-xl font-bold text-gray-800 mb-4">Info Harga</h3>
                  <div className="bg-gradient-to-br from-yellow-50 to-orange-50 p-4 rounded-lg mb-4">
                    <p className="text-gray-600 text-sm mb-1">Harga Robux</p>
                    <p className="text-3xl font-bold text-orange-600">Rp {PRICE_PER_ROBUX}</p>
                    <p className="text-xs text-gray-500 mt-1">per Robux</p>
                  </div>
                  <div className="space-y-2 text-sm text-gray-600">
                    <p>✓ Proses cepat</p>
                    <p>✓ Aman terpercaya</p>
                    <p>✓ Support 24/7</p>
                    <p>✓ Minimum order {MIN_ROBUX} Robux</p>
                  </div>
                </div>
              </div>
            </div>

            {orders.length > 0 && (
              <div className="mt-8 bg-white rounded-xl shadow-lg p-8">
                <div className="flex items-center justify-between mb-6">
                  <h2 className="text-2xl font-bold text-gray-800">Riwayat Pesanan</h2>
                  <div className="flex items-center gap-2">
                    <button onClick={clearOrders} className="px-3 py-1 text-sm rounded bg-red-100 text-red-700 hover:bg-red-200" aria-label="Hapus semua riwayat">Hapus</button>
                  </div>
                </div>

                <div className="space-y-3">
                  {orders.map(order => (
                    <div key={order.id} className="bg-gray-50 p-4 rounded-lg border border-gray-200 flex justify-between items-center">
                      <div className="flex-1 flex items-center gap-3">
                        {order.avatar ? (
                          <img src={order.avatar} alt={order.displayName} className="w-12 h-12 rounded-lg"
                               onError={(e) => { e.currentTarget.src = `https://ui-avatars.com/api/?name=${encodeURIComponent(order.displayName)}&size=150&background=3B82F6&color=fff&bold=true`; }} loading="lazy" />
                        ) : (
                          <div className="w-12 h-12 rounded-lg bg-blue-200 flex items-center justify-center text-white font-bold">
                            {order.displayName ? order.displayName.charAt(0).toUpperCase() : '?'}
                          </div>
                        )}
                        <div>
                          <p className="font-semibold text-gray-800">{order.displayName}</p>
                          <p className="text-sm text-gray-600">{order.robux} Robux • {order.time}</p>
                        </div>
                      </div>
                      <div className="text-right">
                        <p className="font-bold text-gray-800">Rp {order.price.toLocaleString('id-ID')}</p>
                        <button
                          onClick={() => handlePayment(order.id)}
                          disabled={String(order.status).includes('✓')}
                          className={`mt-2 px-4 py-1 rounded text-sm font-semibold transition-colors ${String(order.status).includes('✓') ? 'bg-green-100 text-green-700 cursor-default' : 'bg-blue-600 hover:bg-blue-700 text-white'}`}
                          aria-label={String(order.status).includes('✓') ? 'Selesai' : 'Bayar'}
                        >
                          {String(order.status).includes('✓') ? 'Selesai' : 'Bayar'}
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </div>
        </div>
      );
    }

    ReactDOM.createRoot(document.getElementById('root')).render(<RobuxShop />);
  </script>
</body>
</html>
