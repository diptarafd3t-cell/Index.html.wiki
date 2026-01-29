/* --- FOOTER STYLE --- */
.site-footer {
    margin-top: 100px;
    padding: 40px 0;
    border-top: 1px solid #333;
    background: rgba(26, 26, 26, 0.8);
    backdrop-filter: blur(10px);
    border-radius: 20px 20px 0 0;
    text-align: center;
}

.footer-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 15px;
}

.footer-socials {
    display: flex;
    gap: 20px;
    margin-bottom: 10px;
}

.footer-socials a {
    font-size: 1.2rem;
    color: #888;
    transition: 0.3s;
}

.footer-socials a:hover {
    color: var(--primary);
    transform: scale(1.2);
}

.copyright {
    font-size: 0.85rem;
    color: #666;
    letter-spacing: 1px;
    text-transform: uppercase;
}

.footer-tagline {
    font-family: 'Pacifico', cursive;
    color: #444;
    font-size: 1rem;
}
    <footer class="site-footer">
        <div class="footer-content">
            <div class="footer-socials">
                <a href="https://www.facebook.com/share/14XQtgeVUnb/" title="Facebook">FB</a>
                <a href="https://wa.me/qr/KMJH36GYYS26B1" title="WhatsApp">WA</a>
                <a href="mailto:contact@diptarafder.com" title="Email">✉</a>
            </div>

            <div class="footer-tagline">"I can create & I can erase..."</div>
            
            <div class="copyright">
                &copy; 2026 <span style="color: var(--primary);">Dip Tarafder</span> | Official Dashboard
            </div>
        </div>
    </footer>
