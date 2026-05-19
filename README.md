<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TIQS Content Ops System</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-main: #0f0f11;
            --bg-card: #18181b;
            --bg-hover: #27272a;
            --border-color: #3f3f46;
            --text-primary: #f4f4f5;
            --text-secondary: #a1a1aa;
            
            /* Pastel Colors for Badges */
            --pastel-green: #d1fae5;
            --text-green: #065f46;
            --pastel-red: #fee2e2;
            --text-red: #991b1b;
            --pastel-yellow: #fef3c7;
            --text-yellow: #92400e;
            --pastel-blue: #e0f2fe;
            --text-blue: #075985;
            --pastel-purple: #f3e8ff;
            --text-purple: #6b21a8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-primary);
            display: flex;
            height: 100vh;
            overflow: hidden;
        }

        /* Sidebar */
        .sidebar {
            width: 260px;
            background-color: var(--bg-card);
            border-right: 1px solid var(--border-color);
            padding: 24px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 1px;
            color: #ffffff;
            margin-bottom: 20px;
        }

        .logo span {
            color: var(--text-secondary);
            font-weight: 400;
            font-size: 14px;
        }

        .nav-item {
            padding: 10px 16px;
            border-radius: 8px;
            color: var(--text-secondary);
            cursor: pointer;
            transition: all 0.2s;
            font-weight: 500;
        }

        .nav-item:hover, .nav-item.active {
            background-color: var(--bg-hover);
            color: var(--text-primary);
        }

        /* Main Content */
        .main-content {
            flex: 1;
            display: flex;
            flex-direction: column;
            padding: 32px 40px;
            overflow-y: auto;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 32px;
        }

        .header h1 {
            font-size: 24px;
            font-weight: 600;
        }

        .header-actions button {
            background-color: var(--text-primary);
            color: var(--bg-main);
            border: none;
            padding: 10px 20px;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            transition: opacity 0.2s;
        }

        .header-actions button:hover {
            opacity: 0.9;
        }

        /* Table Dashboard */
        .table-container {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            overflow: hidden;
        }

        .table-header {
            padding: 16px 24px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            gap: 20px;
            align-items: center;
        }

        .tab {
            color: var(--text-secondary);
            font-weight: 500;
            cursor: pointer;
            padding-bottom: 4px;
        }

        .tab.active {
            color: var(--text-primary);
            border-bottom: 2px solid var(--text-primary);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 16px 24px;
            border-bottom: 1px solid var(--border-color);
        }

        th {
            color: var(--text-secondary);
            font-weight: 500;
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        tr:last-child td {
            border-bottom: none;
        }

        tr:hover td {
            background-color: rgba(255, 255, 255, 0.02);
        }

        /* Badges */
        .badge {
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            display: inline-block;
        }

        .badge.green { background-color: var(--pastel-green); color: var(--text-green); }
        .badge.red { background-color: var(--pastel-red); color: var(--text-red); }
        .badge.yellow { background-color: var(--pastel-yellow); color: var(--text-yellow); }
        .badge.blue { background-color: var(--pastel-blue); color: var(--text-blue); }
        .badge.purple { background-color: var(--pastel-purple); color: var(--text-purple); }

        .link-text {
            color: var(--text-secondary);
            text-decoration: underline;
            font-size: 13px;
            cursor: pointer;
        }

        .link-text:hover {
            color: var(--text-primary);
        }

        .timestamp {
            font-family: monospace;
            background-color: var(--bg-hover);
            padding: 2px 6px;
            border-radius: 4px;
            color: var(--text-primary);
            font-size: 12px;
        }
    </style>
</head>
<body>

    <aside class="sidebar">
        <div class="logo">TIQS <span>CMS</span></div>
        <div class="nav-item">📊 Trades Master</div>
        <div class="nav-item active">🎬 Content Pipeline</div>
        <div class="nav-item">📈 Analytics</div>
        <div class="nav-item">⚙️ Settings</div>
    </aside>

    <main class="main-content">
        <header class="header">
            <div>
                <h1>Content Production Pipeline</h1>
                <p style="color: var(--text-secondary); font-size: 14px; margin-top: 4px;">Manage scripts, video assets, and approvals</p>
            </div>
            <div class="header-actions">
                <button>+ New Content Task</button>
            </div>
        </header>

        <div class="table-container">
            <div class="table-header">
                <div class="tab active">List View</div>
                <div class="tab">Kanban Board</div>
                <div class="tab">Calendar</div>
            </div>

            <table>
                <thead>
                    <tr>
                        <th>Stock / Trade</th>
                        <th>Content Pillar</th>
                        <th>Approval Status</th>
                        <th>Assets (Drive)</th>
                        <th>Feedback / Timestamps</th>
                        <th>Daily Views</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td style="font-weight: 500;">Adani Ports<br><span style="font-size: 12px; color: var(--text-secondary);">Target Hit (+4.5%)</span></td>
                        <td><span class="badge blue">Performance</span></td>
                        <td><span class="badge yellow">🟡 Needs Edit</span></td>
                        <td>
                            <span class="link-text">Raw Video</span><br>
                            <span class="link-text">Edit_v1</span>
                        </td>
                        <td style="font-size: 13px; color: var(--text-secondary); max-width: 250px;">
                            <span class="timestamp">0:14</span> - Text thoda bada karo.<br>
                            <span class="timestamp">0:28</span> - RA Disclaimer add karo.
                        </td>
                        <td style="color: var(--text-secondary);">Pending</td>
                    </tr>

                    <tr>
                        <td style="font-weight: 500;">NIFTY CE<br><span style="font-size: 12px; color: var(--text-secondary);">SL Hit (-2.0%)</span></td>
                        <td><span class="badge purple">Transparency</span></td>
                        <td><span class="badge green">🟢 Approved</span></td>
                        <td>
                            <span class="link-text" style="color: var(--text-primary);">Final_Edit_v2</span>
                        </td>
                        <td style="font-size: 13px; color: var(--text-secondary);">
                            Perfect. Ready to post!
                        </td>
                        <td style="font-weight: 600;">14,520 👀</td>
                    </tr>

                    <tr>
                        <td style="font-weight: 500;">ITC<br><span style="font-size: 12px; color: var(--text-secondary);">Running Trade</span></td>
                        <td><span class="badge green">Retail Playbook</span></td>
                        <td><span class="badge blue">🔵 Raw Uploaded</span></td>
                        <td>
                            <span class="link-text">Raw Video</span>
                        </td>
                        <td style="font-size: 13px; color: var(--text-secondary);">
                            Waiting for editor to upload v1.
                        </td>
                        <td style="color: var(--text-secondary);">-</td>
                    </tr>

                    <tr>
                        <td style="font-weight: 500;">False Breakout<br><span style="font-size: 12px; color: var(--text-secondary);">Educational</span></td>
                        <td><span class="badge red">Trading Academy</span></td>
                        <td><span class="badge" style="background-color: var(--bg-hover); color: var(--text-secondary);">⚪ Script Stage</span></td>
                        <td>
                            <span class="link-text">View Script</span>
                        </td>
                        <td style="font-size: 13px; color: var(--text-secondary);">
                            Shooting scheduled for tomorrow.
                        </td>
                        <td style="color: var(--text-secondary);">-</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </main>

</body>
</html>
