    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    
    body {
        background-color: #f5f5f5;
        color: var(--dark);
        line-height: 1.6;
    }
    
    .container {
        width: 90%;
        max-width: 1200px;
        margin: 0 auto;
        padding: 0 15px;
    }
    
    .btn {
        display: inline-block;
        background: var(--primary);
        color: white;
        padding: 10px 20px;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        text-decoration: none;
        font-size: 16px;
        transition: all 0.3s ease;
    }
    
    .btn:hover {
        background: var(--primary-dark);
        transform: translateY(-2px);
        box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }
    
    .btn-secondary {
        background: var(--secondary);
    }
    
    .btn-secondary:hover {
        background: #F57C00;
    }
    
    .btn-whatsapp {
        background: #25D366;
    }
    
    .btn-whatsapp:hover {
        background: #128C7E;
    }
    
    .btn-email {
        background: #EA4335;
    }
    
    .btn-email:hover {
        background: #D14836;
    }
    
    .btn-admin {
        background: #9C27B0;
    }
    
    .btn-admin:hover {
        background: #7B1FA2;
    }
    
    section {
        padding: 60px 0;
    }
    
    .section-title {
        text-align: center;
        margin-bottom: 40px;
        font-size: 32px;
        color: var(--primary);
    }
    
    /* Header Styles */
    header {
        background-color: white;
        box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        position: sticky;
        top: 0;
        z-index: 100;
    }
    
    .header-container {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 15px 0;
    }
    
    .logo {
        display: flex;
        align-items: center;
    }
    
    .logo i {
        color: var(--primary);
        font-size: 28px;
        margin-right: 10px;
    }
    
    .logo h1 {
        font-size: 24px;
        color: var(--primary);
    }
    
    nav ul {
        display: flex;
        list-style: none;
        align-items: center;
    }
    
    nav ul li {
        margin-left: 25px;
    }
    
    nav ul li a {
        text-decoration: none;
        color: var(--dark);
        font-weight: 500;
        transition: color 0.3s;
    }
    
    nav ul li a:hover {
        color: var(--primary);
    }
    
    .cart-icon {
        position: relative;
        cursor: pointer;
    }
    
    .cart-count {
        position: absolute;
        top: -8px;
        right: -8px;
        background: var(--secondary);
        color: white;
        border-radius: 50%;
        width: 18px;
        height: 18px;
        font-size: 12px;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    
    .user-info {
        display: flex;
        align-items: center;
        gap: 10px;
    }
    
    .user-avatar {
        width: 36px;
        height: 36px;
        border-radius: 50%;
        background-color: var(--primary);
        color: white;
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: bold;
    }
    
    .admin-badge {
        background: #9C27B0;
        color: white;
        padding: 2px 8px;
        border-radius: 12px;
        font-size: 12px;
        margin-left: 5px;
    }
    
    /* Hero Section */
    .hero {
        background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1619566636858-adf3ef46400b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80');
        background-size: cover;
        background-position: center;
        color: white;
        text-align: center;
        padding: 100px 0;
    }
    
    .hero h2 {
        font-size: 48px;
        margin-bottom: 20px;
    }
    
    .hero p {
        font-size: 20px;
        margin-bottom: 30px;
        max-width: 700px;
        margin-left: auto;
        margin-right: auto;
    }
    
    /* Login Section */
    .login-section, .register-section {
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 60vh;
    }
    
    .login-container, .register-container {
        background: white;
        border-radius: 8px;
        padding: 40px;
        box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        width: 100%;
        max-width: 400px;
    }
    
    .login-container h2, .register-container h2 {
        text-align: center;
        margin-bottom: 30px;
        color: var(--primary);
    }
    
    .login-tabs {
        display: flex;
        margin-bottom: 20px;
        border-bottom: 1px solid var(--light-gray);
    }
    
    .login-tab {
        flex: 1;
        padding: 10px;
        text-align: center;
        cursor: pointer;
        border-bottom: 2px solid transparent;
        transition: all 0.3s;
    }
    
    .login-tab.active {
        border-bottom: 2px solid var(--primary);
        color: var(--primary);
        font-weight: bold;
    }
    
    .form-group {
        margin-bottom: 20px;
    }
    
    .form-group label {
        display: block;
        margin-bottom: 8px;
        font-weight: 500;
    }
    
    .form-group input, .form-group select {
        width: 100%;
        padding: 12px;
        border: 1px solid var(--light-gray);
        border-radius: 4px;
        font-size: 16px;
    }
    
    .login-btn, .register-btn {
        width: 100%;
        padding: 12px;
        margin-top: 10px;
    }
    
    .register-link, .login-link {
        text-align: center;
        margin-top: 20px;
    }
    
    .register-link a, .login-link a {
        color: var(--primary);
        text-decoration: none;
    }
    
    .register-link a:hover, .login-link a:hover {
        text-decoration: underline;
    }
    
    /* Fruits Section */
    .fruits-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
        gap: 30px;
    }
    
    .fruit-card {
        background: white;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        transition: transform 0.3s;
        position: relative;
    }
    
    .fruit-card:hover {
        transform: translateY(-5px);
    }
    
    .fruit-img {
        height: 200px;
        background-size: cover;
        background-position: center;
    }
    
    .stock-badge {
        position: absolute;
        top: 10px;
        right: 10px;
        padding: 5px 10px;
        border-radius: 4px;
        font-size: 12px;
        font-weight: bold;
    }
    
    .in-stock {
        background: var(--primary);
        color: white;
    }
    
    .out-of-stock {
        background: #f44336;
        color: white;
    }
    
    .fruit-info {
        padding: 20px;
    }
    
    .fruit-info h3 {
        margin-bottom: 10px;
        font-size: 20px;
    }
    
    .fruit-price {
        color: var(--primary);
        font-weight: bold;
        font-size: 18px;
        margin-bottom: 15px;
    }
    
    .fruit-price::before {
        content: "₹";
    }
    
    .quantity-controls {
        display: flex;
        align-items: center;
        margin-bottom: 15px;
    }
    
    .quantity-btn {
        background: var(--light-gray);
        border: none;
        width: 30px;
        height: 30px;
        border-radius: 50%;
        cursor: pointer;
        display: flex;
        justify-content: center;
        align-items: center;
    }
    
    .quantity {
        margin: 0 10px;
        font-weight: bold;
    }
    
    /* Orders Section */
    .orders-section {
        background-color: var(--light);
    }
    
    .orders-container {
        background: white;
        border-radius: 8px;
        padding: 30px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    
    .order-card {
        background: white;
        border-radius: 8px;
        padding: 20px;
        margin-bottom: 20px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        border-left: 4px solid var(--primary);
    }
    
    .order-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 15px;
        padding-bottom: 10px;
        border-bottom: 1px solid var(--light-gray);
    }
    
    .order-id {
        font-weight: bold;
        color: var(--primary);
        font-size: 18px;
    }
    
    .order-date {
        color: var(--gray);
        font-size: 14px;
    }
    
    .order-status {
        padding: 5px 10px;
        border-radius: 4px;
        font-size: 12px;
        font-weight: bold;
    }
    
    .status-pending {
        background: #FFF3CD;
        color: #856404;
    }
    
    .status-ready {
        background: #D1ECF1;
        color: #0C5460;
    }
    
    .status-completed {
        background: #D4EDDA;
        color: #155724;
    }
    
    .order-details {
        margin-bottom: 15px;
    }
    
    .order-items {
        margin-bottom: 10px;
    }
    
    .order-item {
        display: flex;
        justify-content: space-between;
        margin-bottom: 5px;
    }
    
    .order-total {
        display: flex;
        justify-content: space-between;
        font-weight: bold;
        margin-top: 10px;
        padding-top: 10px;
        border-top: 1px solid var(--light-gray);
    }
    
    .tracking-container {
        margin-top: 15px;
        padding: 15px;
        background: var(--light);
        border-radius: 8px;
    }
    
    .tracking-title {
        font-weight: bold;
        margin-bottom: 10px;
        color: var(--primary);
    }
    
    .tracking-steps {
        display: flex;
        justify-content: space-between;
        position: relative;
        margin: 20px 0;
    }
    
    .tracking-steps::before {
        content: '';
        position: absolute;
        top: 15px;
        left: 0;
        right: 0;
        height: 2px;
        background: var(--light-gray);
        z-index: 1;
    }
    
    .tracking-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        position: relative;
        z-index: 2;
    }
    
    .step-icon {
        width: 30px;
        height: 30px;
        border-radius: 50%;
        background: white;
        border: 2px solid var(--light-gray);
        display: flex;
        align-items: center;
        justify-content: center;
        margin-bottom: 5px;
        font-size: 14px;
    }
    
    .step-label {
        font-size: 12px;
        text-align: center;
        max-width: 80px;
    }
    
    .step-active .step-icon {
        background: var(--primary);
        border-color: var(--primary);
        color: white;
    }
    
    .step-completed .step-icon {
        background: var(--primary);
        border-color: var(--primary);
        color: white;
    }
    
    .step-completed .step-label {
        color: var(--primary);
        font-weight: bold;
    }
    
    .step-active .step-label {
        color: var(--primary);
        font-weight: bold;
    }
    
    .tracking-info {
        margin-top: 15px;
        padding: 10px;
        background: white;
        border-radius: 4px;
        font-size: 14px;
    }
    
    .no-orders {
        text-align: center;
        padding: 40px;
        color: var(--gray);
    }
    
    .area-restriction {
        background: #fff3cd;
        border: 1px solid #ffeaa7;
        border-radius: 8px;
        padding: 20px;
        margin-bottom: 30px;
        text-align: center;
    }
    
    .area-restriction h3 {
        color: #856404;
        margin-bottom: 10px;
    }
    
    .area-restriction p {
        color: #856404;
        margin-bottom: 15px;
    }
    
    /* Admin Panel - Hidden on front page */
    .admin-panel {
        position: fixed;
        bottom: 20px;
        right: 20px;
        background: var(--dark);
        color: white;
        padding: 15px;
        border-radius: 8px;
        box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        z-index: 999;
        max-width: 300px;
        max-height: 400px;
        overflow-y: auto;
        display: none; /* Hidden by default */
    }
    
    .admin-panel.visible {
        display: block; /* Only show when admin is logged in */
    }
    
    .admin-panel h3 {
        margin-bottom: 10px;
        color: var(--secondary);
    }
    
    .admin-orders {
        max-height: 200px;
        overflow-y: auto;
        margin-bottom: 15px;
    }
    
    .admin-order {
        background: rgba(255,255,255,0.1);
        padding: 8px;
        margin-bottom: 8px;
        border-radius: 4px;
        font-size: 12px;
    }
    
    .admin-order.new {
        border-left: 3px solid var(--secondary);
    }
    
    .admin-order.ready {
        border-left: 3px solid #4CAF50;
    }
    
    .order-actions {
        margin-top: 5px;
        display: flex;
        gap: 5px;
    }
    
    .order-action-btn {
        background: rgba(255,255,255,0.2);
        border: none;
        color: white;
        padding: 3px 6px;
        border-radius: 3px;
        font-size: 10px;
        cursor: pointer;
    }
    
    /* Admin Dashboard */
    .admin-dashboard {
        background: white;
        border-radius: 8px;
        padding: 30px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        margin-bottom: 30px;
    }
    
    .admin-dashboard h2 {
        margin-bottom: 20px;
        color: var(--primary);
    }
    
    .dashboard-stats {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 20px;
        margin-bottom: 30px;
    }
    
    .stat-card {
        background: var(--light);
        padding: 20px;
        border-radius: 8px;
        text-align: center;
    }
    
    .stat-value {
        font-size: 32px;
        font-weight: bold;
        color: var(--primary);
        margin-bottom: 5px;
    }
    
    .stat-label {
        color: var(--gray);
        font-size: 14px;
    }
    
    .user-management, .product-management {
        margin-top: 30px;
    }
    
    .user-management h3, .product-management h3 {
        margin-bottom: 20px;
        color: var(--primary);
    }
    
    .product-list, .user-list {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
        gap: 20px;
    }
    
    .product-edit-card, .user-edit-card {
        background: var(--light);
        padding: 20px;
        border-radius: 8px;
    }
    
    .product-edit-card h4, .user-edit-card h4 {
        margin-bottom: 15px;
        color: var(--dark);
    }
    
    .edit-form {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }
    
    .edit-form input, .edit-form select {
        padding: 8px;
        border: 1px solid var(--light-gray);
        border-radius: 4px;
    }
    
    .edit-actions {
        display: flex;
        gap: 10px;
        margin-top: 10px;
    }
    
    /* Orders Management */
    .orders-management {
        margin-top: 30px;
    }
    
    .orders-management h3 {
        margin-bottom: 20px;
        color: var(--primary);
    }
    
    .orders-table {
        width: 100%;
        border-collapse: collapse;
        background: white;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    
    .orders-table th, .orders-table td {
        padding: 12px 15px;
        text-align: left;
        border-bottom: 1px solid var(--light-gray);
    }
    
    .orders-table th {
        background: var(--primary);
        color: white;
        font-weight: 600;
    }
    
    /* Users Table */
    .users-table {
        width: 100%;
        border-collapse: collapse;
        background: white;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        margin-top: 20px;
    }
    
    .users-table th, .users-table td {
        padding: 12px 15px;
        text-align: left;
        border-bottom: 1px solid var(--light-gray);
    }
    
    .users-table th {
        background: var(--primary);
        color: white;
        font-weight: 600;
    }
    
    /* Checkout Modal */
    .modal {
        display: none;
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0,0,0,0.5);
        z-index: 1000;
        align-items: center;
        justify-content: center;
    }
    
    .modal-content {
        background: white;
        border-radius: 8px;
        padding: 30px;
        width: 90%;
        max-width: 600px;
        max-height: 90vh;
        overflow-y: auto;
        box-shadow: 0 4px 20px rgba(0,0,0,0.2);
    }
    
    .modal-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20px;
        padding-bottom: 15px;
        border-bottom: 1px solid var(--light-gray);
    }
    
    .modal-header h2 {
        color: var(--primary);
    }
    
    .close-modal {
        background: none;
        border: none;
        font-size: 24px;
        cursor: pointer;
        color: var(--gray);
    }
    
    .checkout-form {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 20px;
    }
    
    .checkout-form .form-group {
        margin-bottom: 15px;
    }
    
    .full-width {
        grid-column: 1 / -1;
    }
    
    .location-section {
        margin: 20px 0;
        padding: 15px;
        background: var(--light);
        border-radius: 8px;
    }
    
    .location-info {
        margin-top: 10px;
        padding: 10px;
        background: white;
        border-radius: 4px;
        font-size: 14px;
    }
    
    .order-summary {
        margin-top: 20px;
        padding: 15px;
        background: var(--light);
        border-radius: 8px;
    }
    
    .notification-options {
        margin-top: 20px;
        padding: 15px;
        background: var(--light);
        border-radius: 8px;
    }
    
    .notification-buttons {
        display: flex;
        gap: 10px;
        margin-top: 10px;
        flex-wrap: wrap;
    }
    
    /* Contact Section */
    .contact-container {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 40px;
    }
    
    .contact-info {
        background: white;
        padding: 30px;
        border-radius: 8px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    
    .contact-info h3 {
        margin-bottom: 20px;
        color: var(--primary);
    }
    
    .contact-info p {
        margin-bottom: 15px;
        display: flex;
        align-items: center;
    }
    
    .contact-info i {
        margin-right: 10px;
        color: var(--primary);
    }
    
    .contact-form {
        background: white;
        padding: 30px;
        border-radius: 8px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    
    .form-group textarea {
        width: 100%;
        padding: 10px;
        border: 1px solid var(--light-gray);
        border-radius: 4px;
        font-size: 16px;
        resize: vertical;
        min-height: 120px;
    }
    
    /* Footer */
    footer {
        background: var(--dark);
        color: white;
        padding: 40px 0 20px;
    }
    
    .footer-content {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 30px;
        margin-bottom: 30px;
    }
    
    .footer-column h3 {
        margin-bottom: 20px;
        font-size: 18px;
    }
    
    .footer-column ul {
        list-style: none;
    }
    
    .footer-column ul li {
        margin-bottom: 10px;
    }
    
    .footer-column ul li a {
        color: #ccc;
        text-decoration: none;
    }
    
    .social-icons {
        display: flex;
        gap: 15px;
        margin-top: 15px;
    }
    
    .social-icons a {
        color: white;
        font-size: 20px;
    }
    
    .copyright {
        text-align: center;
        padding-top: 20px;
        border-top: 1px solid #444;
        color: #aaa;
        font-size: 14px;
    }
    
    /* Notification */
    .notification {
        position: fixed;
        top: 20px;
        right: 20px;
        background: var(--primary);
        color: white;
        padding: 15px 20px;
        border-radius: 4px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        z-index: 1000;
    }
    
    /* Hidden sections */
    .hidden {
        display: none;
    }
    
    /* Responsive Styles */
    @media (max-width: 768px) {
        .header-container {
            flex-direction: column;
        }
        
        nav ul {
            margin-top: 15px;
        }
        
        .hero h2 {
            font-size: 36px;
        }
        
        .contact-container {
            grid-template-columns: 1fr;
        }
        
        .checkout-form {
            grid-template-columns: 1fr;
        }
        
        .admin-panel {
            bottom: 10px;
            right: 10px;
            left: 10px;
            max-width: none;
        }
        
        .notification-buttons {
            flex-direction: column;
        }
        
        .product-list, .user-list {
            grid-template-columns: 1fr;
        }
        
        .orders-table, .users-table {
            display: block;
            overflow-x: auto;
        }
        
        .tracking-steps {
            flex-direction: column;
            align-items: flex-start;
            gap: 15px;
        }
        
        .tracking-steps::before {
            display: none;
        }
        
        .tracking-step {
            flex-direction: row;
            gap: 10px;
        }
        
        .step-label {
            max-width: none;
        }
    }
    
    @media (max-width: 576px) {
        nav ul li {
            margin-left: 15px;
        }
        
        .hero {
            padding: 60px 0;
        }
        
        .hero h2 {
            font-size: 28px;
        }
        
        .hero p {
            font-size: 16px;
        }
        
        .section-title {
            font-size: 28px;
        }
    }
</style>
