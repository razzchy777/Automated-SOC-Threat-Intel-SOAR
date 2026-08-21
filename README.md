pip install --upgrade pip && pip install -r requirements.txt
bin/cowrie start</code></pre>

    <h3>2. SOAR Workflow Configuration (Shuffle)</h3>
    <ol>
        <li>Log in to Shuffle and create a new workflow named <code>Enterprise SOC Incident Response</code>.</li>
        <li>Configure the 4 operational nodes:
            <ul>
                <li><strong>Node 1 (<code>Incoming-IOC-Alert</code>):</strong> Webhook / Input trigger passing target IP data.</li>
                <li><strong>Node 2 (<code>Virustotal v3 1</code>):</strong> Action <code>get_an_ip_address_report</code> with registered API key and target IP <code>185.220.101.5</code>.</li>
                <li><strong>Node 3 (<code>Email 1</code>):</strong> Action <code>send_email_shuffle</code> configured with SOC recipient email and dynamic alert body.</li>
                <li><strong>Node 4 (<code>Automated-Firewall-Blocklist</code>):</strong> Action executing host isolation drop payload (<code>iptables -A INPUT -s 185.220.101.5 -j DROP</code>).</li>
            </ul>
        </li>
    </ol>

    <h3>3. Verification & Execution</h3>
    <ol>
        <li>Click <strong>Save</strong> on the bottom toolbar.</li>
        <li>Click the <strong>Play (▶)</strong> button to trigger execution.</li>
        <li>Verify status <code>200</code> and <code>CONTAINED</code> across all nodes in the <strong>Debug</strong> panel.</li>
    </ol>
</div>

</body>
</html>
