// Initialize Telegram Web App
let tg = window.Telegram.WebApp;

// Initialize on page load
document.addEventListener('DOMContentLoaded', function() {
  // Initialize Telegram Web App
  if (tg) {
    tg.ready();
    tg.expand();
    
    // Set main button
    tg.MainButton.text = "To'lovni tasdiqlash";
    tg.MainButton.show();
    tg.MainButton.onClick(confirmPayment);
  }
  
  // Set theme
  setupTheme();
  
  // Add input listeners
  document.getElementById('amount').addEventListener('input', updateMainButton);
});

// Setup theme based on Telegram
function setupTheme() {
  if (tg && tg.colorScheme) {
    document.documentElement.style.setProperty('--primary-color', tg.themeParams.button_color || '#0088cc');
  }
}

// Set amount from preset
function setAmount(value) {
  document.getElementById('amount').value = value;
  updateMainButton();
}

// Update main button state
function updateMainButton() {
  const amount = parseInt(document.getElementById('amount').value) || 0;
  if (amount < 1000) {
    tg.MainButton.disable();
  } else {
    tg.MainButton.enable();
  }
}

// Selected payment method storage
let selectedPaymentMethod = null;
let selectedPaymentEmoji = null;

// Select payment method
function selectPayment(method, emoji) {
  selectedPaymentMethod = method;
  selectedPaymentEmoji = emoji;
  
  // Visual feedback
  const buttons = document.querySelectorAll('.payment-btn');
  buttons.forEach(btn => {
    btn.style.opacity = '0.5';
    btn.style.pointerEvents = 'none';
  });
  
  event.target.closest('.payment-btn').style.opacity = '1';
  event.target.closest('.payment-btn').style.pointerEvents = 'auto';
  event.target.closest('.payment-btn').style.background = 'rgba(0, 136, 204, 0.3)';
  event.target.closest('.payment-btn').style.borderColor = 'var(--primary-color)';
  
  // Haptic feedback if available
  if (tg && tg.HapticFeedback) {
    tg.HapticFeedback.impactOccurred('light');
  }
}

// Confirm payment
function confirmPayment() {
  const amount = parseInt(document.getElementById('amount').value) || 0;
  const termsAccepted = document.getElementById('terms').checked;
  
  // Validation
  if (amount < 1000) {
    showErrorModal('Minimal to\'lov summasi 1000 UZS');
    return;
  }
  
  if (!selectedPaymentMethod) {
    showErrorModal('To\'lov usulini tanlang');
    return;
  }
  
  if (!termsAccepted) {
    showErrorModal('Shartlar va shartlarni qabul qilishingiz kerak');
    return;
  }
  
  // Process payment
  processPayment(amount, selectedPaymentMethod);
}

// Process payment
function processPayment(amount, method) {
  showLoadingModal();
  
  // Create payment data
  const paymentData = {
    amount: amount,
    method: method,
    timestamp: new Date().toISOString(),
    userId: tg?.initDataUnsafe?.user?.id || 'anonymous',
    userName: tg?.initDataUnsafe?.user?.username || 'unknown'
  };
  
  // Simulate payment processing (replace with actual backend call)
  setTimeout(() => {
    // In production, send to your backend:
    // fetch('/api/payment', {
    //   method: 'POST',
    //   headers: { 'Content-Type': 'application/json' },
    //   body: JSON.stringify(paymentData)
    // }).then(response => response.json())
    //   .then(data => {
    //     if (data.success) {
    //       handlePaymentSuccess(amount, method, data.transactionId);
    //     } else {
    //       handlePaymentError(data.error);
    //     }
    //   })
    //   .catch(error => handlePaymentError(error.message));
    
    // For demo purposes, randomly succeed or fail
    if (Math.random() > 0.3) {
      handlePaymentSuccess(amount, method, 'TXN-' + Math.random().toString(36).substr(2, 9).toUpperCase());
    } else {
      handlePaymentError('To\'lov qayta yo\'naltirish muvaffaq bo\'lmadi. Iltimos qayta urinib ko\'ring.');
    }
  }, 2000);
}

// Handle successful payment
function handlePaymentSuccess(amount, method, transactionId) {
  hideLoadingModal();
  showSuccessModal(`${amount.toLocaleString('uz-UZ')} UZS \n${method} orqali muvaffaqiyatli to'landi.\n\nID: ${transactionId}`);
  
  // Send data to Telegram bot if available
  if (tg && tg.sendData) {
    tg.sendData(JSON.stringify({
      status: 'success',
      amount: amount,
      method: method,
      transactionId: transactionId
    }));
  }
}

// Handle payment error
function handlePaymentError(error) {
  hideLoadingModal();
  showErrorModal(error);
  
  // Reset payment selection
  selectedPaymentMethod = null;
  selectedPaymentEmoji = null;
  const buttons = document.querySelectorAll('.payment-btn');
  buttons.forEach(btn => {
    btn.style.opacity = '1';
    btn.style.pointerEvents = 'auto';
    btn.style.background = '';
    btn.style.borderColor = '';
  });
}

// Show loading modal
function showLoadingModal() {
  document.getElementById('loadingModal').classList.add('show');
}

// Hide loading modal
function hideLoadingModal() {
  document.getElementById('loadingModal').classList.remove('show');
}

// Show success modal
function showSuccessModal(message) {
  document.getElementById('successMessage').textContent = message;
  document.getElementById('successModal').classList.add('show');
  
  if (tg && tg.HapticFeedback) {
    tg.HapticFeedback.notificationOccurred('success');
  }
}

// Close success modal
function closeSuccessModal() {
  document.getElementById('successModal').classList.remove('show');
  
  // Reset form
  document.getElementById('amount').value = 50000;
  selectedPaymentMethod = null;
  selectedPaymentEmoji = null;
  const buttons = document.querySelectorAll('.payment-btn');
  buttons.forEach(btn => {
    btn.style.opacity = '1';
    btn.style.pointerEvents = 'auto';
    btn.style.background = '';
    btn.style.borderColor = '';
  });
  updateMainButton();
}

// Show error modal
function showErrorModal(message) {
  document.getElementById('errorMessage').textContent = message;
  document.getElementById('errorModal').classList.add('show');
  
  if (tg && tg.HapticFeedback) {
    tg.HapticFeedback.notificationOccurred('error');
  }
}

// Close error modal
function closeErrorModal() {
  document.getElementById('errorModal').classList.remove('show');
}

// Handle back button
if (tg && tg.BackButton) {
  tg.BackButton.onClick(() => {
    if (document.getElementById('successModal').classList.contains('show')) {
      closeSuccessModal();
    } else if (document.getElementById('errorModal').classList.contains('show')) {
      closeErrorModal();
    } else {
      tg.close();
    }
  });
  tg.BackButton.show();
}

// Close modals when clicking outside
document.querySelectorAll('.modal').forEach(modal => {
  modal.addEventListener('click', function(e) {
    if (e.target === this && this.classList.contains('show')) {
      if (this.id === 'successModal') {
        closeSuccessModal();
      } else if (this.id === 'errorModal') {
        closeErrorModal();
      }
    }
  });
});

// Format currency
function formatCurrency(amount) {
  return new Intl.NumberFormat('uz-UZ').format(amount) + ' UZS';
}

// Log for debugging
console.log('STAR PAY Telegram Web App initialized');
if (tg && tg.initDataUnsafe?.user) {
  console.log('User:', tg.initDataUnsafe.user);
} 
