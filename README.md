# cc-checklist

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cloud Architecture & Services (SGC204.5C) — Exam Prep Checklist</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-page: #f8fafc;
      --bg-card: #ffffff;
      --text-main: #0f172a;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --primary-blue: #2563eb;
      --primary-purple: #7c3aed;
      --gradient-brand: linear-gradient(135deg, #2563eb 0%, #7c3aed 100%);
      
      /* Mark Badges */
      --m15-bg: #f3e8ff;
      --m15-text: #6b21a8;
      --m15-border: #d8b4fe;

      --m5-bg: #dbeafe;
      --m5-text: #1e40af;
      --m5-border: #93c5fd;

      --m2-bg: #e0f2fe;
      --m2-text: #0369a1;
      --m2-border: #7dd3fc;

      --success: #10b981;
      --danger: #ef4444;
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.05);
      --shadow-md: 0 4px 16px -2px rgba(15, 23, 42, 0.07);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      line-height: 1.55;
      padding-bottom: 4rem;
    }

    /* Header & Dashboard Container */
    .container {
      max-width: 1020px;
      margin: 0 auto;
      padding: 1.25rem;
    }

    .hero-card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: 18px;
      padding: 1.75rem;
      box-shadow: var(--shadow-md);
      margin-bottom: 1.5rem;
      position: relative;
      overflow: hidden;
    }

    .hero-card::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 5px;
      background: var(--gradient-brand);
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: 1rem;
      margin-bottom: 1.25rem;
    }

    .course-pill {
      display: inline-block;
      background: #eff6ff;
      color: var(--primary-blue);
      font-weight: 700;
      font-size: 0.78rem;
      padding: 0.3rem 0.75rem;
      border-radius: 999px;
      border: 1px solid #bfdbfe;
      margin-bottom: 0.5rem;
      letter-spacing: 0.03em;
    }

    h1 {
      font-size: 1.6rem;
      font-weight: 800;
      color: var(--text-main);
      letter-spacing: -0.02em;
    }

    .subtitle {
      color: var(--text-muted);
      font-size: 0.92rem;
      margin-top: 0.25rem;
    }

    /* Action Toolbar */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.55rem 0.95rem;
      font-size: 0.85rem;
      font-weight: 600;
      border-radius: 10px;
      border: 1px solid var(--border-light);
      background: #ffffff;
      color: var(--text-main);
      cursor: pointer;
      transition: all 0.18s ease;
      font-family: inherit;
    }

    .btn:hover {
      background: #f1f5f9;
      border-color: #cbd5e1;
    }

    .btn-primary {
      background: var(--gradient-brand);
      color: #ffffff;
      border: none;
    }

    .btn-primary:hover {
      opacity: 0.92;
      background: var(--gradient-brand);
    }

    .btn-danger {
      color: var(--danger);
      border-color: #fecaca;
      background: #fef2f2;
    }

    .btn-danger:hover {
      background: #fee2e2;
    }

    /* Overall Progress Box */
    .overall-progress-box {
      background: #f8fafc;
      border: 1px solid var(--border-light);
      border-radius: 14px;
      padding: 1.15rem 1.25rem;
    }

    .progress-stats-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 0.6rem;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .progress-label {
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--text-main);
    }

    .progress-numbers {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .count-badge {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text-muted);
      background: #ffffff;
      padding: 0.2rem 0.65rem;
      border-radius: 8px;
      border: 1px solid var(--border-light);
    }

    .percent-big {
      font-size: 1.35rem;
      font-weight: 800;
      background: var(--gradient-brand);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .progress-track {
      width: 100%;
      height: 12px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: var(--gradient-brand);
      border-radius: 999px;
      transition: width 0.35s cubic-bezier(0.4, 0, 0.2, 1);
    }

    /* Mini Unit Overview Grid */
    .unit-summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 0.85rem;
      margin-top: 1.15rem;
    }

    .mini-unit-card {
      background: #ffffff;
      border: 1px solid var(--border-light);
      border-radius: 12px;
      padding: 0.85rem 1rem;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .mini-unit-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-sm);
      border-color: #cbd5e1;
    }

    .mini-unit-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.82rem;
      font-weight: 700;
      margin-bottom: 0.45rem;
    }

    .mini-track {
      height: 6px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .mini-fill {
      height: 100%;
      width: 0%;
      background: var(--gradient-brand);
      transition: width 0.3s ease;
    }

    /* Controls Bar */
    .controls-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      margin-bottom: 1rem;
    }

    .filter-group {
      display: flex;
      gap: 0.4rem;
      flex-wrap: wrap;
    }

    .filter-btn {
      padding: 0.4rem 0.8rem;
      border-radius: 8px;
      border: 1px solid var(--border-light);
      background: #ffffff;
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .filter-btn.active {
      background: #eef2ff;
      color: var(--primary-purple);
      border-color: #c7d2fe;
    }

    /* Unit Accordion Cards */
    .unit-card {
      background: var(--bg-card);
      border: 1px solid var(--border-light);
      border-radius: 16px;
      box-shadow: var(--shadow-sm);
      margin-bottom: 1.25rem;
      overflow: hidden;
    }

    .unit-header {
      padding: 1.2rem 1.4rem;
      background: #ffffff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      cursor: pointer;
      user-select: none;
      border-bottom: 1px solid transparent;
      transition: background 0.15s ease;
    }

    .unit-header:hover {
      background: #fafbff;
    }

    .unit-card.expanded .unit-header {
      border-bottom-color: var(--border-light);
    }

    .unit-title-area {
      flex: 1;
    }

    .unit-badge-row {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      flex-wrap: wrap;
      margin-bottom: 0.3rem;
    }

    .unit-tag {
      background: var(--gradient-brand);
      color: #ffffff;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.2rem 0.65rem;
      border-radius: 6px;
      letter-spacing: 0.03em;
    }

    .blueprint-tag {
      font-size: 0.78rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .unit-title {
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text-main);
    }

    .unit-right {
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .unit-progress-pill {
      text-align: right;
      min-width: 110px;
    }

    .unit-progress-text {
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--primary-blue);
      display: block;
      margin-bottom: 0.25rem;
    }

    .unit-mini-bar {
      width: 100%;
      height: 6px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .unit-mini-bar-fill {
      height: 100%;
      width: 0%;
      background: var(--gradient-brand);
      transition: width 0.3s ease;
    }

    .chevron-btn {
      width: 34px;
      height: 34px;
      border-radius: 8px;
      border: 1px solid var(--border-light);
      background: #f8fafc;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--text-muted);
      transition: transform 0.25s ease;
      flex-shrink: 0;
    }

    .unit-card.expanded .chevron-btn {
      transform: rotate(180deg);
      background: #eef2ff;
      color: var(--primary-purple);
    }

    .unit-body {
      display: none;
      padding: 1.25rem 1.4rem 1.5rem;
    }

    .unit-card.expanded .unit-body {
      display: block;
    }

    .syllabus-box {
      background: #f8fafc;
      border-left: 3px solid var(--primary-purple);
      padding: 0.75rem 1rem;
      border-radius: 0 10px 10px 0;
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 1.35rem;
    }

    .syllabus-box strong {
      color: var(--text-main);
    }

    /* Mark Sections inside Unit */
    .mark-section {
      margin-bottom: 1.5rem;
    }

    .mark-section:last-child {
      margin-bottom: 0;
    }

    .section-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 0.75rem;
      padding-bottom: 0.45rem;
      border-bottom: 1px dashed var(--border-light);
    }

    .mark-label {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      font-size: 0.82rem;
      font-weight: 700;
      padding: 0.3rem 0.75rem;
      border-radius: 8px;
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .mark-15 {
      background: var(--m15-bg);
      color: var(--m15-text);
      border: 1px solid var(--m15-border);
    }

    .mark-5 {
      background: var(--m5-bg);
      color: var(--m5-text);
      border: 1px solid var(--m5-border);
    }

    .mark-2 {
      background: var(--m2-bg);
      color: var(--m2-text);
      border: 1px solid var(--m2-border);
    }

    .sub-part-tag {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--text-muted);
      margin: 0.75rem 0 0.45rem;
      display: block;
    }

    /* Question Items */
    .question-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
    }

    .question-item {
      display: flex;
      align-items: flex-start;
      gap: 0.8rem;
      padding: 0.78rem 0.95rem;
      border-radius: 11px;
      border: 1px solid var(--border-light);
      background: #ffffff;
      cursor: pointer;
      transition: all 0.16s ease;
    }

    .question-item:hover {
      border-color: #cbd5e1;
      background: #fafbff;
    }

    .question-item.checked {
      background: #f8fafc;
      border-color: #e2e8f0;
    }

    .question-item.checked .q-text {
      text-decoration: line-through;
      color: #94a3b8;
    }

    .q-checkbox {
      appearance: none;
      -webkit-appearance: none;
      width: 20px;
      height: 20px;
      min-width: 20px;
      border: 2px solid #cbd5e1;
      border-radius: 6px;
      margin-top: 2px;
      cursor: pointer;
      position: relative;
      transition: all 0.15s ease;
      background: #ffffff;
    }

    .q-checkbox:hover {
      border-color: var(--primary-purple);
    }

    .q-checkbox:checked {
      background: var(--gradient-brand);
      border-color: transparent;
    }

    .q-checkbox:checked::after {
      content: "";
      position: absolute;
      left: 6px;
      top: 2px;
      width: 5px;
      height: 10px;
      border: solid white;
      border-width: 0 2.2px 2.2px 0;
      transform: rotate(45deg);
    }

    .q-content {
      flex: 1;
      font-size: 0.93rem;
      color: var(--text-main);
    }

    .q-num {
      font-weight: 700;
      color: var(--primary-purple);
      margin-right: 0.35rem;
    }

    .question-item.checked .q-num {
      color: #94a3b8;
    }

    /* Info / Hosting Modal */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.45);
      backdrop-filter: blur(3px);
      z-index: 100;
      align-items: center;
      justify-content: center;
      padding: 1rem;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: #ffffff;
      border-radius: 16px;
      max-width: 500px;
      width: 100%;
      padding: 1.5rem;
      box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.15);
      border: 1px solid var(--border-light);
    }

    .modal-card h3 {
      font-size: 1.15rem;
      margin-bottom: 0.65rem;
      color: var(--text-main);
    }

    .modal-card p, .modal-card li {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 0.55rem;
    }

    .modal-card ol {
      padding-left: 1.25rem;
      margin-bottom: 1rem;
    }

    /* Blueprint & Exam Pointers Footer */
    .pointers-card {
      background: #ffffff;
      border: 1px solid var(--border-light);
      border-radius: 16px;
      padding: 1.35rem;
      margin-top: 1.5rem;
      box-shadow: var(--shadow-sm);
    }

    .pointers-card h3 {
      font-size: 1rem;
      margin-bottom: 0.65rem;
      color: var(--primary-purple);
    }

    .pointers-card ul {
      padding-left: 1.2rem;
      font-size: 0.88rem;
      color: var(--text-muted);
    }

    .pointers-card li {
      margin-bottom: 0.4rem;
    }

    /* Responsive */
    @media (max-width: 680px) {
      .hero-card {
        padding: 1.25rem;
      }
      h1 {
        font-size: 1.3rem;
      }
      .unit-header {
        padding: 1rem;
        flex-direction: column;
        align-items: flex-start;
      }
      .unit-right {
        width: 100%;
        justify-content: space-between;
        padding-top: 0.5rem;
        border-top: 1px solid #f1f5f9;
      }
      .unit-progress-pill {
        text-align: left;
        flex: 1;
        margin-right: 1rem;
      }
      .unit-body {
        padding: 1rem;
      }
    }

    /* Print Styles */
    @media print {
      body {
        background: #ffffff;
        padding: 0;
      }
      .toolbar, .controls-bar, .chevron-btn, .modal-backdrop {
        display: none !important;
      }
      .unit-card {
        break-inside: avoid;
        box-shadow: none;
        border: 1px solid #cbd5e1;
      }
      .unit-body {
        display: block !important;
      }
      .hero-card {
        box-shadow: none;
        border: 1px solid #cbd5e1;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- Top Dashboard Card -->
    <header class="hero-card">
      <div class="header-top">
        <div>
          <span class="course-pill">SGC204.5C • EXAM PREPARATION CHECKLIST</span>
          <h1>Cloud Architecture &amp; Services</h1>
          <p class="subtitle">Max Marks: 80 • Duration: 4 Hours • Organized by Unit &amp; Question Weightage (15M → 5M → 2M)</p>
        </div>

        <div class="toolbar">
          <button class="btn btn-primary" onclick="window.print()" title="Print or Save as PDF">
            🖨️ Print / Save PDF
          </button>
          <button class="btn" onclick="openShareModal()">
            🔗 Share with Classmates
          </button>
          <button class="btn btn-danger" onclick="resetAllProgress()">
            ↺ Reset All
          </button>
        </div>
      </div>

      <!-- Overall Progress -->
      <div class="overall-progress-box">
        <div class="progress-stats-row">
          <span class="progress-label">Overall Preparation Progress</span>
          <div class="progress-stats-row" style="margin-bottom:0;">
            <span class="count-badge" id="overallCountBadge">0 / 0 Completed</span>
            <span class="percent-big" id="overallPercentText">0%</span>
          </div>
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="overallProgressFill"></div>
        </div>

        <!-- Per-unit quick stats -->
        <div class="unit-summary-grid" id="miniUnitGrid"></div>
      </div>
    </header>

    <!-- Controls Bar -->
    <div class="controls-bar">
      <div class="filter-group" id="filterGroup">
        <button class="filter-btn active" data-filter="all" onclick="setFilter('all')">All Questions</button>
        <button class="filter-btn" data-filter="pending" onclick="setFilter('pending')">Pending Only</button>
        <button class="filter-btn" data-filter="completed" onclick="setFilter('completed')">Completed Only</button>
      </div>

      <div class="filter-group">
        <button class="filter-btn" onclick="toggleAllUnits(true)">Expand All Units</button>
        <button class="filter-btn" onclick="toggleAllUnits(false)">Collapse All Units</button>
      </div>
    </div>

    <!-- Main Checklist Container -->
    <main id="unitsContainer"></main>

    <!-- Exam Blueprint Pointers -->
    <section class="pointers-card">
      <h3>💡 Exam Preparation Pointers Based on Blueprint</h3>
      <ul>
        <li><strong>Highest Weightage:</strong> Unit II (41 marks) and Unit I (34 marks) carry over half of the total question pool. Unit II alone gives you two 15-mark essay questions.</li>
        <li><strong>Repeated High-Probability Questions:</strong> Notice how certain topics repeat across sections in your question bank—prioritize NIST Reference Architecture (Unit IV), Computing Paradigm Comparisons (Unit I), Cloud Deployment Models (Unit II), and SaaS Lifecycle / VM Migration (Unit III).</li>
      </ul>
    </section>
  </div>

  <!-- Share / Hosting Guide Modal -->
  <div class="modal-backdrop" id="shareModal" onclick="if(event.target === this) closeShareModal()">
    <div class="modal-card">
      <h3>🔗 How to Share This Checklist</h3>
      <p>Because this is a standalone offline HTML file saved locally on your device, a live public URL isn't generated automatically. You can share it in two easy ways:</p>
      <ol>
        <li><strong>Send the File Directly:</strong> Share this <code>.html</code> file on WhatsApp, Telegram, or Google Drive. Classmates can tap to open it in their phone or laptop browser—everyone's progress saves privately on their own device.</li>
        <li><strong>Create a Free Live Link in 10 Seconds:</strong> Go to <strong>app.netlify.com/drop</strong> on your browser and drag-and-drop this HTML file onto the page to get an instant shareable link.</li>
      </ol>
      <div style="display:flex; justify-content:flex-end; gap:0.5rem;">
        <button class="btn btn-primary" onclick="closeShareModal()">Got it</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'sgc204_5c_exam_checklist_v1';

    const examData = [
      {
        id: 'unit1',
        unitLabel: 'Unit I',
        title: 'Introduction to Cloud Computing',
        syllabus: 'Computing Paradigms (Parallel, Distributed, Cluster, Grid, Cloud), Comparisons, History, Characteristics, Advantages & Disadvantages, Applications, and Trends.',
        blueprint: 'Sec A (2 Qs) • Sec B (2 Qs) • Sec C (1 Q) • Sec D (1 Q) • 34 Marks',
        sections: [
          {
            marks: '15 Marks Questions',
            badgeClass: 'mark-15',
            subGroups: [
              {
                label: 'Part – C (15 Marks each)',
                questions: [
                  { num: '1.', text: 'Compare cluster computing, grid computing, and cloud computing in terms of their architectural characteristics, resource utilization, and applications.' },
                  { num: '2.', text: 'Compare Traditional Computing, Distributed Computing, Cluster Computing, Grid Computing, and Cloud Computing with respect to architecture, scalability, resource utilization, cost, and applications.' },
                  { num: '3.', text: 'Compare parallel, distributed, cluster, grid, and cloud computing based on their architecture, resource management, scalability, cost, and applications.' }
                ]
              }
            ]
          },
          {
            marks: '5 Marks Questions',
            badgeClass: 'mark-5',
            subGroups: [
              {
                label: 'Part – B (5 Marks each)',
                questions: [
                  { num: '1.', text: 'Assess the benefits and limitations of cloud computing and explain its applications in various domains.' },
                  { num: '2.', text: 'Compare parallel computing and distributed computing in terms of their architecture and operation.' },
                  { num: '3.', text: 'Explain cloud elasticity and scalability with suitable examples.' },
                  { num: '4.', text: 'Differentiate between distributed computing and cloud computing.' },
                  { num: '5.', text: 'Analyze the advantages, disadvantages, and applications of cloud computing.' }
                ]
              },
              {
                label: 'Part – D (5 Marks – Compulsory Case-Based / Analytical)',
                questions: [
                  { num: '1.', text: 'Explain the key characteristics of cloud computing.' },
                  { num: '2.', text: 'Analyze the emerging trends in cloud computing and their significance in modern computing environments.' },
                  { num: '3.', text: 'An e-commerce platform experiences heavy traffic during festive sales. Explain how elasticity, auto-scaling, and load balancing help maintain performance.' }
                ]
              }
            ]
          },
          {
            marks: '2 Marks Questions',
            badgeClass: 'mark-2',
            subGroups: [
              {
                label: 'Part – A (2 Marks each)',
                questions: [
                  { num: '1.', text: 'Differentiate between elasticity and scalability in cloud computing.' },
                  { num: '2.', text: 'Parallel Computing – Definition.' },
                  { num: '3.', text: 'Characteristics of Cloud Computing.' },
                  { num: '4.', text: 'Trends in Cloud Computing.' },
                  { num: '5.', text: 'Cloud Computing – Definition.' }
                ]
              }
            ]
          }
        ]
      },
      {
        id: 'unit2',
        unitLabel: 'Unit II',
        title: 'Cloud Computing Architecture',
        syllabus: 'Comparison with Traditional (Client/Server) Architecture, Services at Various Levels, How Cloud Works, Deployment Models (Public, Private, Hybrid, Community), Private-Public Integration, Advantages & Disadvantages.',
        blueprint: 'Sec A (3 Qs) • Sec B (1 Q) • Sec C (2 Qs) • Sec D (0 Qs) • 41 Marks',
        sections: [
          {
            marks: '15 Marks Questions',
            badgeClass: 'mark-15',
            subGroups: [
              {
                label: 'Part – C (15 Marks each)',
                questions: [
                  { num: '1.', text: 'Design a hybrid cloud architecture for a university ERP system and justify the selected deployment model.' },
                  { num: '2.', text: 'Explain the services offered at different levels of cloud computing architecture with suitable examples.' },
                  { num: '3.', text: 'Describe the various cloud deployment models, including the advantages and disadvantages of each model.' },
                  { num: '4.', text: 'Explain cloud security, privacy, compliance challenges, and risk mitigation strategies in detail.' },
                  { num: '5.', text: "Design a cloud deployment architecture that combines public and private cloud resources to meet an organization's requirements." },
                  { num: '6.', text: 'a) Analyze the important factors to consider when choosing an appropriate cloud deployment model. b) Explain the different layers of cloud architecture and describe the functions of each layer.' }
                ]
              }
            ]
          },
          {
            marks: '5 Marks Questions',
            badgeClass: 'mark-5',
            subGroups: [
              {
                label: 'Part – B (5 Marks each)',
                questions: [
                  { num: '1.', text: 'Compare traditional client-server architecture with cloud computing architecture.' },
                  { num: '2.', text: 'Explain the security concerns associated with public cloud deployment.' },
                  { num: '3.', text: 'Compare traditional computing with cloud computing based on cost, scalability, and resource management.' }
                ]
              },
              {
                label: 'Part – D (5 Marks – Scenario Questions mapped to Unit II concepts)',
                questions: [
                  { num: '1.', text: 'A multinational company wants to expand globally while minimizing infrastructure cost. Recommend a suitable cloud deployment and service model with justification.' },
                  { num: '2.', text: 'A healthcare organization requires secure storage of patient records while enabling remote access by authorized doctors. Suggest a suitable cloud solution and explain why.' }
                ]
              }
            ]
          },
          {
            marks: '2 Marks Questions',
            badgeClass: 'mark-2',
            subGroups: [
              {
                label: 'Part – A (2 Marks each)',
                questions: [
                  { num: '1.', text: 'Public Cloud Service Providers.' },
                  { num: '2.', text: 'Cloud Computing Infrastructure Components.' },
                  { num: '3.', text: 'Community Cloud – Beneficiary Organizations.' },
                  { num: '4.', text: 'Hybrid Cloud – Deployment Model.' },
                  { num: '5.', text: 'Define multi-tenancy in cloud computing.' },
                  { num: '6.', text: 'What is cloud bursting?' },
                  { num: '7.', text: 'Public Cloud – Definition.' },
                  { num: '8.', text: 'Community Cloud – Key Features.' }
                ]
              }
            ]
          }
        ]
      },
      {
        id: 'unit3',
        unitLabel: 'Unit III',
        title: 'Introduction to Service Models (SaaS & IaaS)',
        syllabus: 'SaaS (Application Development Lifecycle, Challenges, Integration Services, Advantages/Disadvantages) and IaaS (Infrastructure Migration Approaches, Virtual Machines, VM Migration Services, Cloud Infrastructure Services, Advantages/Disadvantages).',
        blueprint: 'Sec A (2 Qs) • Sec B (2 Qs) • Sec C (1 Q) • Sec D (0 Qs) • 29 Marks',
        sections: [
          {
            marks: '15 Marks Questions',
            badgeClass: 'mark-15',
            subGroups: [
              {
                label: 'Part – C (15 Marks each)',
                questions: [
                  { num: '1.', text: 'Describe the lifecycle of cloud application development in the Software as a Service (SaaS) model.' },
                  { num: '2.', text: 'Analyze cloud migration strategies and evaluate various approaches for migrating enterprise applications to cloud environments.' },
                  { num: '3.', text: 'Analyze the development of infrastructure migration approaches, virtual machine migration services, and cloud infrastructure services in Infrastructure as a Service (IaaS).' }
                ]
              }
            ]
          },
          {
            marks: '5 Marks Questions',
            badgeClass: 'mark-5',
            subGroups: [
              {
                label: 'Part – B (5 Marks each)',
                questions: [
                  { num: '1.', text: 'Describe the process of cloud application development lifecycle.' },
                  { num: '2.', text: 'Discuss the challenges and benefits of SaaS integration services.' },
                  { num: '3.', text: 'Describe the process of live virtual machine migration with a suitable example.' },
                  { num: '4.', text: 'Analyze the challenges involved in integrating SaaS services during cloud application development.' },
                  { num: '5.', text: 'Describe virtualization security issues and their mitigation techniques.' },
                  { num: '6.', text: 'Explain the various approaches used for infrastructure migration in Infrastructure as a Service (IaaS).' },
                  { num: '7.', text: 'Discuss the importance of load balancing in cloud infrastructure.' },
                  { num: '8.', text: 'Explain the importance and role of virtual machines in Infrastructure as a Service (IaaS).' },
                  { num: '9.', text: 'Explain cloud orchestration and automation in modern cloud platforms.' }
                ]
              },
              {
                label: 'Part – D (5 Marks – Scenario Questions mapped to Unit III concepts)',
                questions: [
                  { num: '1.', text: 'An educational institution plans to move its Learning Management System (LMS) to the cloud. Discuss the deployment model and migration approach you would recommend.' }
                ]
              }
            ]
          },
          {
            marks: '2 Marks Questions',
            badgeClass: 'mark-2',
            subGroups: [
              {
                label: 'Part – A (2 Marks each)',
                questions: [
                  { num: '1.', text: 'What is auto-provisioning in cloud infrastructure?' },
                  { num: '2.', text: 'Define cloud orchestration.' },
                  { num: '3.', text: 'What is SaaS integration?' },
                  { num: '4.', text: 'Software as a Service (SaaS) – Definition and Advantages.' },
                  { num: '5.', text: 'State the purpose of load balancing in cloud environments.' },
                  { num: '6.', text: 'What is containerization? Give an example.' },
                  { num: '7.', text: 'Virtualization – Role of Hypervisor.' },
                  { num: '8.', text: 'Software as a Service (SaaS) – Definition and Examples.' },
                  { num: '9.', text: 'Infrastructure as a Service (IaaS) – Advantages.' }
                ]
              }
            ]
          }
        ]
      },
      {
        id: 'unit4',
        unitLabel: 'Unit IV',
        title: 'Platform as a Service (PaaS) & Case Studies',
        syllabus: 'How PaaS Works, PaaS Components, Use Cases, Benefits, Case Study of NIST Architecture, Service Model Case Studies on GCP and AWS.',
        blueprint: 'Sec A (1 Q) • Sec B (1 Q) • Sec C (1 Q) • Sec D (0 Qs) • 22 Marks',
        sections: [
          {
            marks: '15 Marks Questions',
            badgeClass: 'mark-15',
            subGroups: [
              {
                label: 'Part – C (15 Marks each)',
                questions: [
                  { num: '1.', text: 'Discuss the NIST Cloud Computing Reference Architecture and explain the role of each component in delivering cloud services.' },
                  { num: '2.', text: 'Explain the NIST cloud computing reference architecture and discuss its major components.' },
                  { num: '3.', text: 'Compare the Platform as a Service (PaaS) offerings of Google Cloud Platform (GCP) and Amazon Web Services (AWS), providing suitable use cases for each.' },
                  { num: '4.', text: 'Compare AWS, Microsoft Azure, and Google Cloud Platform service offerings with appropriate use cases.' }
                ]
              }
            ]
          },
          {
            marks: '5 Marks Questions',
            badgeClass: 'mark-5',
            subGroups: [
              {
                label: 'Part – B (5 Marks each)',
                questions: [
                  { num: '1.', text: 'Explain the role of cloud brokers and cloud auditors in cloud service management.' },
                  { num: '2.', text: 'Explain the components, applications, and benefits of Platform as a Service (PaaS).' },
                  { num: '3.', text: 'Describe the main components of Platform as a Service (PaaS).' }
                ]
              },
              {
                label: 'Part – D (5 Marks – Scenario Questions mapped to Unit IV concepts)',
                questions: [
                  { num: '1.', text: 'A startup wants rapid application deployment without managing hardware. Identify the suitable cloud service model and justify your choice.' }
                ]
              }
            ]
          },
          {
            marks: '2 Marks Questions',
            badgeClass: 'mark-2',
            subGroups: [
              {
                label: 'Part – A (2 Marks each)',
                questions: [
                  { num: '1.', text: 'What are cloud brokers?' },
                  { num: '2.', text: 'Platform as a Service (PaaS) – Benefits.' },
                  { num: '3.', text: 'What are the key components of NIST Cloud Reference Architecture?' },
                  { num: '4.', text: 'Platform as a Service (PaaS) – Role in Application Development.' }
                ]
              }
            ]
          }
        ]
      }
    ];

    let checkedState = {};
    let expandedUnits = { unit1: true, unit2: true, unit3: true, unit4: true };
    let currentFilter = 'all';

    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          checkedState = JSON.parse(saved);
        }
      } catch (e) {
        console.warn('LocalStorage unavailable:', e);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(checkedState));
      } catch (e) {
        console.warn('LocalStorage write failed:', e);
      }
    }

    function buildChecklist() {
      const unitsContainer = document.getElementById('unitsContainer');
      const miniUnitGrid = document.getElementById('miniUnitGrid');

      unitsContainer.innerHTML = '';
      miniUnitGrid.innerHTML = '';

      examData.forEach((unit) => {
        // Mini dashboard summary card
        const miniCard = document.createElement('div');
        miniCard.className = 'mini-unit-card';
        miniCard.onclick = () => {
          expandedUnits[unit.id] = true;
          render();
          document.getElementById(`card-${unit.id}`).scrollIntoView({ behavior: 'smooth', block: 'start' });
        };
        miniCard.innerHTML = `
          <div class="mini-unit-top">
            <span>${unit.unitLabel}</span>
            <span id="mini-stat-${unit.id}" style="color: var(--primary-blue);">0/0 (0%)</span>
          </div>
          <div class="mini-track">
            <div class="mini-fill" id="mini-fill-${unit.id}"></div>
          </div>
        `;
        miniUnitGrid.appendChild(miniCard);

        // Full Unit Card
        const unitCard = document.createElement('section');
        unitCard.className = `unit-card ${expandedUnits[unit.id] ? 'expanded' : ''}`;
        unitCard.id = `card-${unit.id}`;

        let sectionsHTML = '';
        let qIndexCounter = 0;

        unit.sections.forEach((sec) => {
          let subGroupsHTML = '';

          sec.subGroups.forEach((sub) => {
            let itemsHTML = '';
            sub.questions.forEach((q) => {
              const qId = `${unit.id}_q_${qIndexCounter++}`;
              const isChecked = !!checkedState[qId];

              if (currentFilter === 'pending' && isChecked) return;
              if (currentFilter === 'completed' && !isChecked) return;

              itemsHTML += `
                <li class="question-item ${isChecked ? 'checked' : ''}" onclick="toggleQuestion('${qId}', event)">
                  <input
                    type="checkbox"
                    class="q-checkbox"
                    id="chk-${qId}"
                    ${isChecked ? 'checked' : ''}
                    onclick="event.stopPropagation(); toggleQuestion('${qId}')"
                  />
                  <div class="q-content">
                    <span class="q-num">${q.num}</span>
                    <span class="q-text">${escapeHTML(q.text)}</span>
                  </div>
                </li>
              `;
            });

            if (itemsHTML) {
              subGroupsHTML += `
                <span class="sub-part-tag">${sub.label}</span>
                <ul class="question-list">${itemsHTML}</ul>
              `;
            }
          });

          if (subGroupsHTML) {
            sectionsHTML += `
              <div class="mark-section">
                <div class="section-header">
                  <span class="mark-label ${sec.badgeClass}">${sec.marks}</span>
                </div>
                ${subGroupsHTML}
              </div>
            `;
          }
        });

        if (!sectionsHTML) {
          sectionsHTML = `<p style="color: var(--text-muted); font-size: 0.9rem; text-align: center; padding: 1rem 0;">No questions match the current filter in ${unit.unitLabel}.</p>`;
        }

        unitCard.innerHTML = `
          <div class="unit-header" onclick="toggleUnit('${unit.id}')">
            <div class="unit-title-area">
              <div class="unit-badge-row">
                <span class="unit-tag">${unit.unitLabel}</span>
                <span class="blueprint-tag">${unit.blueprint}</span>
              </div>
              <h2 class="unit-title">${unit.title}</h2>
            </div>

            <div class="unit-right">
              <div class="unit-progress-pill">
                <span class="unit-progress-text" id="unit-stat-${unit.id}">0 / 0 (0%)</span>
                <div class="unit-mini-bar">
                  <div class="unit-mini-bar-fill" id="unit-bar-${unit.id}"></div>
                </div>
              </div>
              <div class="chevron-btn" aria-label="Toggle Unit">▼</div>
            </div>
          </div>

          <div class="unit-body">
            <div class="syllabus-box">
              <strong>Syllabus Topics:</strong> ${unit.syllabus}
            </div>
            ${sectionsHTML}
          </div>
        `;

        unitsContainer.appendChild(unitCard);
      });

      updateProgressStats();
    }

    function toggleQuestion(qId) {
      checkedState[qId] = !checkedState[qId];
      saveState();
      render();
    }

    function toggleUnit(unitId) {
      expandedUnits[unitId] = !expandedUnits[unitId];
      const card = document.getElementById(`card-${unitId}`);
      if (card) {
        card.classList.toggle('expanded', expandedUnits[unitId]);
      }
    }

    function toggleAllUnits(expand) {
      examData.forEach((u) => {
        expandedUnits[u.id] = expand;
      });
      render();
    }

    function setFilter(filter) {
      currentFilter = filter;
      document.querySelectorAll('#filterGroup .filter-btn').forEach((btn) => {
        btn.classList.toggle('active', btn.dataset.filter === filter);
      });
      render();
    }

    function updateProgressStats() {
      let totalQuestions = 0;
      let totalCompleted = 0;

      examData.forEach((unit) => {
        let unitTotal = 0;
        let unitCompleted = 0;
        let idx = 0;

        unit.sections.forEach((sec) => {
          sec.subGroups.forEach((sub) => {
            sub.questions.forEach(() => {
              const qId = `${unit.id}_q_${idx++}`;
              unitTotal++;
              totalQuestions++;
              if (checkedState[qId]) {
                unitCompleted++;
                totalCompleted++;
              }
            });
          });
        });

        const unitPct = unitTotal > 0 ? Math.round((unitCompleted / unitTotal) * 100) : 0;

        const unitStatEl = document.getElementById(`unit-stat-${unit.id}`);
        const unitBarEl = document.getElementById(`unit-bar-${unit.id}`);
        const miniStatEl = document.getElementById(`mini-stat-${unit.id}`);
        const miniFillEl = document.getElementById(`mini-fill-${unit.id}`);

        if (unitStatEl) unitStatEl.textContent = `${unitCompleted} / ${unitTotal} (${unitPct}%)`;
        if (unitBarEl) unitBarEl.style.width = `${unitPct}%`;
        if (miniStatEl) miniStatEl.textContent = `${unitCompleted}/${unitTotal} (${unitPct}%)`;
        if (miniFillEl) miniFillEl.style.width = `${unitPct}%`;
      });

      const overallPct = totalQuestions > 0 ? Math.round((totalCompleted / totalQuestions) * 100) : 0;
      document.getElementById('overallCountBadge').textContent = `${totalCompleted} / ${totalQuestions} Completed`;
      document.getElementById('overallPercentText').textContent = `${overallPct}%`;
      document.getElementById('overallProgressFill').style.width = `${overallPct}%`;
    }

    function resetAllProgress() {
      if (confirm('Are you sure you want to uncheck all questions and reset your progress?')) {
        checkedState = {};
        saveState();
        render();
      }
    }

    function openShareModal() {
      document.getElementById('shareModal').classList.add('open');
    }

    function closeShareModal() {
      document.getElementById('shareModal').classList.remove('open');
    }

    function escapeHTML(str) {
      return str
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function render() {
      buildChecklist();
    }

    loadState();
    render();
  </script>
</body>
</html>
