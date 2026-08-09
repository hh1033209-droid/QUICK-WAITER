// ===== FIREBASE CONFIG =====
const firebaseConfig = {
  apiKey: "AIzaSyCbTrHGBpcjro_vDfhXeVNiTKHUN5VHC4I",
  authDomain: "quick-waiter-23d2e.firebaseapp.com",
  databaseURL: "https://quick-waiter-23d2e-default-rtdb.firebaseio.com",
  projectId: "quick-waiter-23d2e",
  storageBucket: "quick-waiter-23d2e.firebasestorage.app",
  messagingSenderId: "370370890142",
  appId: "1:370370890142:web:a281512088b977233a2e8f",
  measurementId: "G-0Y1TN6E9JS"
};

// ===== INIT FIREBASE =====
firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.firestore();

// ===== ENABLE OFFLINE PERSISTENCE =====
db.enablePersistence({ synchronizeTabs: true })
  .then(() => console.log('📶 Offline persistence enabled'))
  .catch(err => console.warn('⚠️ Offline persistence error:', err));

// ===== TEA TIME SCHEDULE =====
const TEA_SCHEDULE = {
    morning: { start: 10.33, end: 12.67 },
    evening: { start: 15.33, end: 17.00 }
};

function isTeaAvailable() {
    const now = new Date();
    const hours = now.getHours() + now.getMinutes() / 60;
    const morning = TEA_SCHEDULE.morning;
    const evening = TEA_SCHEDULE.evening;
    return (hours >= morning.start && hours < morning.end) ||
           (hours >= evening.start && hours < evening.end);
}

function showTimeError() {
    const modal = document.getElementById('timeErrorModal');
    if (modal) modal.classList.add('show');
}

function hideTimeError() {
    const modal = document.getElementById('timeErrorModal');
    if (modal) modal.classList.remove('show');
}

// ===== DOM ELEMENTS =====
const form = document.getElementById('orderForm');
const btnTea = document.getElementById('btnTea');
const btnWater = document.getElementById('btnWater');
const teaOptions = document.getElementById('teaOptions');
const waterOptions = document.getElementById('waterOptions');
const cupsInput = document.getElementById('cups');
const waterTypeSelect = document.getElementById('waterType');
const quantityLabel = document.getElementById('quantityLabel');
const submitBtn = document.getElementById('submitOrder');
const ordersList = document.getElementById('ordersList');
const totalOrdersSpan = document.getElementById('totalOrders');
const profileUid = document.getElementById('profileUid');
const profileTotalOrders = document.getElementById('profileTotalOrders');
const userIdDisplay = document.getElementById('userIdDisplay');

// ===== STATE =====
let currentUser = null;
let orderType = 'tea';
let orderCountdownIntervals = {};

// ===== ANONYMOUS AUTH =====
auth.signInAnonymously()
  .then((userCredential) => {
    currentUser = userCredential.user;
    const uid = currentUser.uid.substring(0, 12);
    if (userIdDisplay) userIdDisplay.textContent = uid + '...';
    if (profileUid) profileUid.textContent = uid + '...';
    console.log('✅ Authenticated:', currentUser.uid);
    loadUserOrders();
  })
  .catch((error) => {
    console.error('❌ Auth error:', error);
    document.getElementById('userStatus').className = 'status-dot offline';
  });

// ===== UPDATE QUANTITY LABEL =====
function updateQuantityLabel() {
    if (!quantityLabel) return;
    if (orderType === 'tea') {
        quantityLabel.textContent = '☕ Cups (1-15)';
    } else {
        const type = waterTypeSelect ? waterTypeSelect.value : 'glass';
        if (type === 'bottle') {
            quantityLabel.textContent = '🧴 Bottles (1-3)';
        } else {
            quantityLabel.textContent = '🥛 Glasses (1-6)';
        }
    }
}

// ===== TEA/WATER TOGGLE =====
if (btnTea) {
  btnTea.addEventListener('click', function(e) {
    e.preventDefault();
    orderType = 'tea';
    btnTea.classList.add('active');
    if (btnWater) btnWater.classList.remove('active');
    if (teaOptions) teaOptions.style.display = 'block';
    if (waterOptions) waterOptions.style.display = 'none';
    updateCupsRange();
    updateQuantityLabel();
  });
}

if (btnWater) {
  btnWater.addEventListener('click', function(e) {
    e.preventDefault();
    orderType = 'water';
    btnWater.classList.add('active');
    if (btnTea) btnTea.classList.remove('active');
    if (teaOptions) teaOptions.style.display = 'none';
    if (waterOptions) waterOptions.style.display = 'block';
    updateCupsRange();
    updateQuantityLabel();
  });
}

// ===== WATER TYPE CHANGE =====
if (waterTypeSelect) {
  waterTypeSelect.addEventListener('change', function() {
    updateCupsRange();
    updateQuantityLabel();
  });
}

// ===== UPDATE CUPS RANGE =====
function updateCupsRange() {
  if (!cupsInput) return;
  
  if (orderType === 'water') {
    const waterType = waterTypeSelect ? waterTypeSelect.value : 'glass';
    if (waterType === 'glass') {
      cupsInput.max = 6;
      cupsInput.placeholder = '1-6';
      if (parseInt(cupsInput.value) > 6) cupsInput.value = 6;
    } else {
      cupsInput.max = 3;
      cupsInput.placeholder = '1-3';
      if (parseInt(cupsInput.value) > 3) cupsInput.value = 3;
    }
  } else {
    cupsInput.max = 15;
    cupsInput.placeholder = '1-15';
    if (parseInt(cupsInput.value) > 15) cupsInput.value = 15;
  }
}

// ===== SUBMIT ORDER =====
if (form) {
  form.addEventListener('submit', async function(e) {
    e.preventDefault();
    if (!currentUser) {
      alert('⚠️ Please wait, authenticating...');
      return;
    }

    if (orderType === 'tea' && !isTeaAvailable()) {
      showTimeError();
      return;
    }

    const cups = parseInt(cupsInput ? cupsInput.value : 1);
    let maxCups = 15;
    if (orderType === 'water') {
      maxCups = (waterTypeSelect && waterTypeSelect.value === 'glass') ? 6 : 3;
    }
    if (cups < 1 || cups > maxCups) {
      alert(`⚠️ Please enter quantity between 1-${maxCups}`);
      return;
    }

    const office = document.getElementById('office');
    const recipient = document.getElementById('recipient');
    const callMeCheck = document.getElementById('callMe');
    const officeVal = office ? office.value : 'Galaxy';
    const recipientVal = recipient ? recipient.value : 'Self';
    const callMe = callMeCheck ? callMeCheck.checked : false;

    let duration;
    if (orderType === 'tea') {
      duration = Math.round(20 + (cups - 1) * (30 / 14));
    } else {
      duration = Math.round(5 + (cups - 1) * (10 / 14));
    }
    duration = Math.min(Math.max(duration, 5), 50);

    const now = new Date();
    const deliveryTime = new Date(now.getTime() + duration * 60000);

    const order = {
      userId: currentUser.uid,
      userName: 'Guest',
      orderType: orderType,
      quantity: cups,
      item: `${cups} ${orderType === 'tea' ? 'cup(s)' : (waterTypeSelect && waterTypeSelect.value === 'glass') ? 'glass(es)' : 'bottle(s)'}`,
      office: officeVal,
      recipient: recipientVal,
      callMe: callMe,
      callMeText: callMe ? '✅ Servent bulana hai' : '❌ Servent nahi bulana',
      durationMinutes: duration,
      deliveryTimestamp: deliveryTime.toISOString(),
      orderPlacedAt: now.toISOString(),
      status: 'pending',
      createdAt: firebase.firestore.FieldValue.serverTimestamp()
    };

    if (orderType === 'tea') {
      const patti = document.getElementById('patti');
      const sugar = document.getElementById('sugar');
      order.patti = patti ? patti.value : 'Mid';
      order.sugar = sugar ? sugar.value : 'Mid';
    }
    if (orderType === 'water') {
      order.waterType = waterTypeSelect ? waterTypeSelect.value : 'glass';
    }

    try {
      if (submitBtn) {
        submitBtn.textContent = '⏳ Placing...';
        submitBtn.disabled = true;
        submitBtn.style.opacity = '0.7';
      }
      await db.collection('orders').add(order);
      if (submitBtn) {
        submitBtn.textContent = '✅ Done!';
        setTimeout(() => {
          submitBtn.textContent = '📤 Place Order';
          submitBtn.disabled = false;
          submitBtn.style.opacity = '1';
        }, 1000);
      }
      if (form) form.reset();
      if (cupsInput) cupsInput.value = 1;
      if (callMeCheck) callMeCheck.checked = false;
      updateCupsRange();
      updateQuantityLabel();
    } catch (error) {
      console.error('❌ Order error:', error);
      alert('⚠️ Failed to place order. Please check your connection.');
      if (submitBtn) {
        submitBtn.textContent = '📤 Place Order';
        submitBtn.disabled = false;
        submitBtn.style.opacity = '1';
      }
    }
  });
}

// ===== TIME ERROR MODAL CONTROLS =====
document.addEventListener('DOMContentLoaded', function() {
    const dismissBtn = document.getElementById('timeErrorDismissBtn');
    if (dismissBtn) {
        dismissBtn.addEventListener('click', hideTimeError);
    }
    const closeBtn = document.getElementById('timeErrorCloseBtn');
    if (closeBtn) {
        closeBtn.addEventListener('click', function() {
            const callWaiter = document.getElementById('callWaiterFromError');
            const officeSelect = document.getElementById('errorOfficeSelect');
            if (callWaiter && callWaiter.checked) {
                const office = officeSelect ? officeSelect.value : 'Galaxy';
                const waiterOrder = {
                    userId: currentUser ? currentUser.uid : 'guest',
                    userName: 'Guest',
                    orderType: 'waiter_request',
                    office: office,
                    callMe: true,
                    callMeText: '✅ Waiter requested (out of schedule)',
                    timestamp: firebase.firestore.FieldValue.serverTimestamp()
                };
                db.collection('waiter_requests').add(waiterOrder)
                    .then(() => {
                        alert('✅ Waiter has been notified! They will come to ' + office);
                        hideTimeError();
                    })
                    .catch(err => {
                        alert('⚠️ Error sending request: ' + err.message);
                    });
            } else {
                alert('ℹ️ Please tick the box to call a waiter, or wait for tea time.');
            }
        });
    }
});

// ===== LOAD USER ORDERS =====
function loadUserOrders() {
  if (!currentUser || !ordersList) return;
  db.collection('orders')
    .where('userId', '==', currentUser.uid)
    .orderBy('createdAt', 'desc')
    .onSnapshot((snapshot) => {
      Object.keys(orderCountdownIntervals).forEach(key => {
        clearInterval(orderCountdownIntervals[key]);
      });
      orderCountdownIntervals = {};
      ordersList.innerHTML = '';
      let count = 0;
      snapshot.forEach((doc) => {
        const data = doc.data();
        count++;
        const card = createOrderCard(doc.id, data);
        if (card) ordersList.appendChild(card);
        startOrderCountdown(doc.id, data);
      });
      if (totalOrdersSpan) totalOrdersSpan.textContent = count;
      if (profileTotalOrders) profileTotalOrders.textContent = count;
    }, (error) => {
      console.error('❌ Load orders error:', error);
    });
}

// ===== CREATE ORDER CARD =====
function createOrderCard(id, data) {
  if (!data) return null;
  const card = document.createElement('div');
  card.className = 'order-card';
  card.id = `order-${id}`;
  const typeIcon = data.orderType === 'tea' ? '🍵' : '💧';
  const statusClass = data.status || 'pending';
  const statusLabels = {
    pending: '🟡 Pending',
    preparing: '🔵 Preparing',
    delivered: '🟢 Delivered'
  };
  let details = `<span>${data.item || 'N/A'}</span>`;
  details += `<span>🏢 ${data.office || 'N/A'}</span>`;
  details += `<span>👤 ${data.recipient || 'Self'}</span>`;
  if (data.callMe) {
    details += `<span class="servent-yes">🧑‍🍳 Servent bulana</span>`;
  } else {
    details += `<span class="servent-no">🚫 Servent nahi</span>`;
  }
  if (data.orderType === 'tea') {
    details += `<span>☕ P:${data.patti || 'Mid'} S:${data.sugar || 'Mid'}</span>`;
  }
  if (data.orderType === 'water' && data.waterType) {
    details += `<span>${data.waterType === 'glass' ? '🥛 Glass' : '🧴 Bottle'}</span>`;
  }
  const orderTime = new Date(data.orderPlacedAt || data.createdAt?.toDate() || new Date());
  const duration = data.durationMinutes || 25;
  const endTime = new Date(orderTime.getTime() + duration * 60000);
  const now = new Date();
  const remainingSeconds = Math.max(0, Math.floor((endTime - now) / 1000));
  card.innerHTML = `
    <div class="order-header">
      <span class="order-type-icon">${typeIcon}</span>
      <span class="status-badge ${statusClass}">${statusLabels[statusClass] || statusClass}</span>
    </div>
    <div class="order-details">${details}</div>
    <div class="order-time">
      <span>⏱️ ${data.durationMinutes || 25} min</span>
      <span class="order-countdown" id="countdown-${id}">⏳ ${formatTime(remainingSeconds)}</span>
    </div>
  `;
  return card;
}

// ===== START COUNTDOWN =====
function startOrderCountdown(orderId, data) {
  if (!data) return;
  const orderTime = new Date(data.orderPlacedAt || data.createdAt?.toDate() || new Date());
  const duration = data.durationMinutes || 25;
  const endTime = new Date(orderTime.getTime() + duration * 60000);
  if (orderCountdownIntervals[orderId]) clearInterval(orderCountdownIntervals[orderId]);
  orderCountdownIntervals[orderId] = setInterval(() => {
    const now = new Date();
    const remainingSeconds = Math.max(0, Math.floor((endTime - now) / 1000));
    const countdownElement = document.getElementById(`countdown-${orderId}`);
    if (countdownElement) {
      if (remainingSeconds <= 0) {
        countdownElement.textContent = '⏳ 00:00 ✅';
        clearInterval(orderCountdownIntervals[orderId]);
      } else {
        countdownElement.textContent = `⏳ ${formatTime(remainingSeconds)}`;
      }
    } else {
      clearInterval(orderCountdownIntervals[orderId]);
    }
  }, 1000);
}

// ===== FORMAT TIME =====
function formatTime(seconds) {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
}

// ===== BOTTOM NAVIGATION =====
document.addEventListener('DOMContentLoaded', function() {
  const navItems = document.querySelectorAll('.nav-item');
  const sections = {
    order: document.getElementById('orderSection'),
    orders: document.getElementById('ordersSection'),
    profile: document.getElementById('profileSection')
  };
  navItems.forEach(function(item) {
    item.addEventListener('click', function(e) {
      e.preventDefault();
      e.stopPropagation();
      const tab = this.dataset.tab;
      navItems.forEach(function(n) {
        n.classList.remove('active');
      });
      this.classList.add('active');
      Object.keys(sections).forEach(function(key) {
        if (sections[key]) {
          sections[key].classList.remove('active');
        }
      });
      if (sections[tab]) {
        sections[tab].classList.add('active');
      }
    });
  });
});

// ===== AUTH STATE CHANGE =====
auth.onAuthStateChanged((user) => {
  if (user) {
    currentUser = user;
    document.getElementById('userStatus').className = 'status-dot online';
    const uid = user.uid.substring(0, 12);
    if (userIdDisplay) userIdDisplay.textContent = uid + '...';
    if (profileUid) profileUid.textContent = uid + '...';
    console.log('✅ User online:', uid);
  } else {
    document.getElementById('userStatus').className = 'status-dot offline';
    console.log('❌ User offline');
  }
});

// ===== INIT =====
updateCupsRange();
updateQuantityLabel();

// ===== FORCE MOBILE VIEW =====
function forceMobileView() {
  if (window.innerWidth > 768) {
    document.body.style.zoom = Math.min(window.innerWidth / 480, 2);
  }
}
window.addEventListener('resize', forceMobileView);
forceMobileView();

console.log('✅ Quick Waiter App Loaded Successfully!');