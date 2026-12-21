<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>QueryVault — PRiSMA Data Quality Catalog</title>
<style>
  :root {
    --bg: #f8fafc; --surface: #ffffff; --border: #e2e8f0;
    --text: #0f172a; --muted: #64748b; --primary: #2563eb; --primary-dark: #1d4ed8;
    --fmt-bg: #e0f2fe; --fmt-tx: #0369a1;
    --con-bg: #fef3c7; --con-tx: #b45309;
    --pro-bg: #ede9fe; --pro-tx: #6d28d9;
    --rng-bg: #dcfce7; --rng-tx: #15803d;
    --open-bg: #fee2e2; --open-tx: #b91c1c;
    --inv-bg: #fef3c7; --inv-tx: #b45309;
    --res-bg: #dcfce7; --res-tx: #15803d;
  }
  * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { margin: 0; background: var(--bg); color: var(--text); }
  header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 14px 24px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; position: sticky; top: 0; z-index: 10; }
  .brand { font-size: 20px; font-weight: 700; color: var(--text); display: flex; align-items: center; gap: 8px; }
  .brand span { color: var(--primary); }
  .tabs { display: flex; gap: 6px; background: #f1f5f9; padding: 4px; border-radius: 10px; }
  .tab-btn { border: none; background: transparent; padding: 8px 14px; border-radius: 7px; font-weight: 600; font-size: 13px; cursor: pointer; color: var(--muted); display: flex; align-items: center; gap: 6px; }
  .tab-btn.active { background: var(--surface); color: var(--text); box-shadow: 0 1px 2px rgba(0,0,0,0.08); }
  .count-pill { background: #e2e8f0; color: #334155; font-size: 11px; padding: 2px 7px; border-radius: 99px; }
  .tab-btn.active .count-pill { background: #dbeafe; color: var(--primary-dark); }
  .actions { display: flex; gap: 8px; flex-wrap: wrap; }
  button.btn { padding: 8px 12px; border-radius: 8px; border: 1px solid var(--border); background: var(--surface); font-size: 13px; font-weight: 600; cursor: pointer; color: var(--text); }
  button.btn:hover { background: #f1f5f9; }
  button.btn-primary { background: var(--primary); color: #fff; border-color: var(--primary); }
  button.btn-primary:hover { background: var(--primary-dark); }
  main { max-width: 1280px; margin: 0 auto; padding: 20px 24px 48px; }
  .toolbar { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; align-items: center; }
  input[type="text"], select, textarea { padding: 9px 12px; border: 1px solid var(--border); border-radius: 8px; font-size: 13px; background: var(--surface); color: var(--text); }
  .search-box { flex: 1; min-width: 240px; }
  .pills { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 18px; }
  .pill { padding: 6px 12px; border-radius: 99px; border: 1px solid var(--border); background: var(--surface); font-size: 12px; font-weight: 600; cursor: pointer; color: var(--muted); }
  .pill.active { background: var(--primary); color: #fff; border-color: var(--primary); }
  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(360px, 1fr)); gap: 16px; }
  .card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 16px; display: flex; flex-direction: column; gap: 10px; }
  .card-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
  .qid { font-size: 11px; font-weight: 700; color: var(--muted); font-family: monospace; }
  .title { font-size: 15px; font-weight: 700; margin: 2px 0 0; }
  .badges { display: flex; flex-wrap: wrap; gap: 6px; }
  .badge { font-size: 11px; font-weight: 600; padding: 3px 8px; border-radius: 6px; }
  .b-fmt { background: var(--fmt-bg); color: var(--fmt-tx); }
  .b-con { background: var(--con-bg); color: var(--con-tx); }
  .b-pro { background: var(--pro-bg); color: var(--pro-tx); }
  .b-rng { background: var(--rng-bg); color: var(--rng-tx); }
  .b-open { background: var(--open-bg); color: var(--open-tx); }
  .b-inv { background: var(--inv-bg); color: var(--inv-tx); }
  .b-res { background: var(--res-bg); color: var(--res-tx); }
  .b-neutral { background: #f1f5f9; color: #334155; }
  .desc { font-size: 13px; color: #334155; line-height: 1.45; }
  .instr { font-size: 12px; background: #f8fafc; border-left: 3px solid var(--primary); padding: 8px 10px; border-radius: 4px; color: #1e293b; }
  .meta { font-size: 11px; color: var(--muted); display: flex; flex-wrap: wrap; gap: 10px; margin-top: auto; padding-top: 8px; border-top: 1px solid #f1f5f9; }
  .card-actions { display: flex; gap: 6px; flex-wrap: wrap; }
  .mini-btn { font-size: 11px; padding: 4px 8px; border-radius: 6px; border: 1px solid var(--border); background: #fff; cursor: pointer; font-weight: 600; color: #334155; }
  .mini-btn:hover { background: #f1f5f9; }
  table { width: 100%; border-collapse: collapse; background: var(--surface); border-radius: 12px; overflow: hidden; border: 1px solid var(--border); font-size: 12px; }
  th, td { padding: 10px 12px; border-bottom: 1px solid var(--border); text-align: left; vertical-align: top; }
  th { background: #f1f5f9; font-weight: 700; color: #334155; }
  .hidden { display: none !important; }
  .modal-backdrop { position: fixed; inset: 0; background: rgba(15,23,42,0.45); display: flex; align-items: center; justify-content: center; z-index: 50; padding: 16px; }
  .modal { background: var(--surface); width: 100%; max-width: 560px; border-radius: 14px; padding: 20px; max-height: 90vh; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; }
  .modal h3 { margin: 0 0 4px; }
  .form-row { display: flex; flex-direction: column; gap: 4px; }
  .form-row label { font-size: 12px; font-weight: 600; color: #334155; }
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
</style>
</head>
<body>
<header>
  <div class="brand">Query<span>Vault</span></div>
  <div class="tabs">
    <button class="tab-btn active" id="tabCatalogBtn" onclick="switchTab('catalog')">Query Catalog <span class="count-pill" id="catalogCount">0</span></button>
    <button class="tab-btn" id="tabIssuesBtn" onclick="switchTab('issues')">Issues &amp; Resolutions <span class="count-pill" id="issuesCount">0</span></button>
  </div>
  <div class="actions">
    <button class="btn" id="viewToggleBtn" onclick="toggleView()">Table View</button>
    <button class="btn" onclick="exportCSV()">Export CSV</button>
    <button class="btn" onclick="exportJSON()">Export JSON</button>
    <button class="btn btn-primary" id="addPrimaryBtn" onclick="openModal()">+ Add Query</button>
  </div>
</header>

<main>
  <!-- CATALOG SECTION -->
  <section id="catalogSection">
    <div class="toolbar">
      <input type="text" class="search-box" id="searchInput" placeholder="Search edit type, description, form (e.g., MNH09), variable, or R script..." oninput="renderCatalog()" />
      <select id="scriptFilter" onchange="renderCatalog()"><option value="All">All R Scripts</option></select>
      <select id="studyFilter" onchange="renderCatalog()"><option value="All">All Studies</option></select>
      <select id="statusFilter" onchange="renderCatalog()">
        <option value="All">All Statuses</option>
        <option value="In use">In use</option>
        <option value="On hold">On hold</option>
      </select>
    </div>
    <div class="pills" id="categoryPills"></div>
    <div id="catalogContainer"></div>
  </section>

  <!-- ISSUES SECTION -->
  <section id="issuesSection" class="hidden">
    <div class="toolbar">
      <input type="text" class="search-box" id="issueSearch" placeholder="Search issue title, related query, form, or resolution notes..." oninput="renderIssues()" />
      <select id="issueStatusFilter" onchange="renderIssues()">
        <option value="All">All Statuses</option>
        <option value="Open">Open</option>
        <option value="Investigating">Investigating</option>
        <option value="Resolved">Resolved</option>
      </select>
    </div>
    <div class="grid" id="issuesContainer"></div>
  </section>
</main>

<!-- QUERY MODAL -->
<div class="modal-backdrop hidden" id="queryModal">
  <div class="modal">
    <h3 id="queryModalTitle">Add New Query</h3>
    <input type="hidden" id="qEditId" />
    <div class="form-row"><label>Edit Type / Query Name</label><input type="text" id="qEditType" /></div>
    <div class="form-row"><label>Function / Description</label><textarea id="qDesc" rows="3"></textarea></div>
    <div class="form-row"><label>Site Given Instruction</label><textarea id="qInstr" rows="2"></textarea></div>
    <div class="form-grid">
      <div class="form-row"><label>Category</label>
        <select id="qCat">
          <option>Data Formatting</option>
          <option>Data Consistency</option>
          <option>Protocol Compliance</option>
          <option>Valid Range Checks</option>
        </select>
      </div>
      <div class="form-row"><label>Study</label><input type="text" id="qStudy" value="PRISMA MNH" /></div>
    </div>
    <div class="form-grid">
      <div class="form-row"><label>Relevant Forms</label><input type="text" id="qForms" placeholder="e.g., MNH09, MNH10" /></div>
      <div class="form-row"><label>R Script File Name</label><input type="text" id="qFile" placeholder="e.g., 04_VisitType..." /></div>
    </div>
    <div class="form-grid">
      <div class="form-row"><label>Responsible</label><input type="text" id="qResp" value="Precious" /></div>
      <div class="form-row"><label>Status</label><select id="qStatus"><option>In use</option><option>On hold</option></select></div>
    </div>
    <div class="form-row"><label>Notes</label><input type="text" id="qNotes" /></div>
    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-top:8px;">
      <button class="btn hidden" id="qDeleteBtn" style="color:#b91c1c;border-color:#fecaca;background:#fef2f2;" onclick="deleteQuery()">Delete</button>
      <div style="display:flex; gap:8px; margin-left:auto;">
        <button class="btn" onclick="closeModals()">Cancel</button>
        <button class="btn btn-primary" onclick="saveQuery()">Save Query</button>
      </div>
    </div>
  </div>
</div>

<!-- ISSUE MODAL -->
<div class="modal-backdrop hidden" id="issueModal">
  <div class="modal">
    <h3 id="issueModalTitle">Log New Issue</h3>
    <input type="hidden" id="iEditId" />
    <div class="form-row"><label>Issue Title</label><input type="text" id="iTitle" /></div>
    <div class="form-grid">
      <div class="form-row"><label>Related Query / Edit Type</label><input type="text" id="iQuery" /></div>
      <div class="form-row"><label>Form or R Script</label><input type="text" id="iForm" /></div>
    </div>
    <div class="form-grid">
      <div class="form-row"><label>Study</label><input type="text" id="iStudy" value="PRISMA MNH" /></div>
      <div class="form-row"><label>Status</label><select id="iStatus"><option>Open</option><option>Investigating</option><option>Resolved</option></select></div>
    </div>
    <div class="form-grid">
      <div class="form-row"><label>Reported By</label><input type="text" id="iBy" value="Precious" /></div>
      <div class="form-row"><label>Date Raised</label><input type="text" id="iDate" value="2026-12-21" /></div>
    </div>
    <div class="form-row"><label>Date Resolved (optional)</label><input type="text" id="iDateResolved" placeholder="YYYY-MM-DD" /></div>
    <div class="form-row"><label>Issue Description</label><textarea id="iDesc" rows="3"></textarea></div>
    <div class="form-row"><label>Resolution Notes (if resolved)</label><textarea id="iRes" rows="2"></textarea></div>
    <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-top:8px;">
      <button class="btn hidden" id="iDeleteBtn" style="color:#b91c1c;border-color:#fecaca;background:#fef2f2;" onclick="deleteIssue()">Delete</button>
      <div style="display:flex; gap:8px; margin-left:auto;">
        <button class="btn" onclick="closeModals()">Cancel</button>
        <button class="btn btn-primary" onclick="saveIssue()">Save Issue</button>
      </div>
    </div>
  </div>
</div>

<script>
const DEFAULT_QUERIES = [{"id": "Q-001", "editType": "Extra Variable", "description": "Flags any variables that are in the data uploaded to Synapse, but does not exist in the data dictionary.", "instruction": "Revisit data dictionary to double check variable naming and spelling. If extra variable is not in data dictionary, please remove prior to uploading.", "forms": "ALL FORMS", "categories": ["Data Formatting"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "01_CoreVar_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-002", "editType": "Missing Variable", "description": "Flags any variables that are in the data dictionary, but are not in data uploaded to Synapse.", "instruction": "Revisit data dictionary to double check variable naming and spelling. If the variable is missing from the data, please add.", "forms": "ALL FORMS", "categories": ["Data Formatting"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "01_CoreVar_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-003", "editType": "Duplicate ID", "description": "Flags any MomIDs that are duplicated in the dataset. A duplicate is defined as the occurrence of more than one MomID with the same visit type for a given form.", "instruction": "Confirm if entries are true duplicates. If true duplicate, please remove the duplicated/extra entry.", "forms": "MNH09, MNH01, MNH03, MNH04, MNH05, MNH06, MNH02, MNH07, MNH08, MNH10, MNH11, MNH12, MNH13, MNH14, MNH15, MNH16, MNH17, MNH18, MNH19, MNH20, MNH21, MNH22, MNH23, MNH24, MNH25, MNH26, MNH36, MNH30, MNH31, MNH32", "categories": ["Data Consistency", "Data Formatting"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-004", "editType": "MomID Missing Enrollment Form", "description": "Flags any MomIDs with ANC and PNC forms (MNH04-MNH26), but is missing an enrollment form.", "instruction": "Revisit enrollment form for these participants.", "forms": "MNH02, ALL FORMS", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-005", "editType": "LB_REMAPP3_TRI: Trimester and GA Mismatch", "description": "Calculated trimester and recorded trimester value do not match", "instruction": "Gestational age at the visit does not match the trimester indication, please confirm the GA and trimester indication in LB_REMAPP3_TRI match", "forms": "MNH07, MNH08, MNH01, MNH02", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-006", "editType": "Participant Not Enrolled in ReMAPP Aim3", "description": "Participant marked for ReMAPP Aim 3 but not found in enrollment list", "instruction": "LB_REMAPP3 == 1 and PREGID is not in ReMapp ID list provided", "forms": "MNH07, MNH08, MNH02", "categories": ["Protocol Compliance"], "study": "REMAPP", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-007", "editType": "Invalid Response", "description": "Flags any variables with an invalid response option. Example: valid responses are 1 (Yes) and 0 (No), but data reports 1 (Yes) and 2 (No).", "instruction": "Review data dictionary to confirm response option coding matches programming. If no correction is needed, leave a comment detailing why this out of range value is valid.", "forms": "ALL FORMS", "categories": ["Data Consistency", "Valid Range Checks"], "study": "REMAPP", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-008", "editType": "Out of Range", "description": "Flags any continuous variables that are outside the minimum and maximum range defined in the data dictionary.", "instruction": "Review lab values and/or data dictionary to confirm coding matches programming. Leave comment if out-of-range value is valid.", "forms": "ALL FORMS", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-009", "editType": "VisitDate is a default value", "description": "The visit date is a default/placeholder and needs to be reviewed", "instruction": "VISIT_OBSSTDAT is equal to any of the default dates: 1907-07-07, 1905-05-05, 2007-07-07", "forms": "ALL FORMS", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-010", "editType": "VisitDate Before Delivery", "description": "The visit date in post delivery forms (MNH10, MNH11) occurs before delivery date", "instruction": "MAT_DELIVERY_DATE > VISIT_OBSSTDAT", "forms": "MNH10, MNH11", "categories": ["Data Consistency", "Data Formatting"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-011", "editType": "Pulse Pressure Out of Range", "description": "PP exceeds 100, <12.5% of systolic, or biologically impossible values.", "instruction": "Review systolic and diastolic pressures.", "forms": "MNH09, MNH06, MNH10", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-012", "editType": "MNH10 Discharge < MNH09 Admission", "description": "Flags records where the hospital discharge date, TRANSFER_OHOENDAT (MNH10) is prior to the hospital admission date, MAT_LD_OHOSTDAT (MNH09).", "instruction": "Verify dates in MNH09 and MNH10. Discharge date cannot be prior to the admission date; please correct if there is a data entry error.", "forms": "MNH09, MNH10", "categories": ["Data Consistency", "Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-013", "editType": "Hospital Stay >= 10 Days", "description": "Flags records where the hospital stay duration (from MNH09 admission to MNH10 discharge) is calculated to be 10 days or more.", "instruction": "Verify the admission and discharge dates in MNH09 and MNH10 to confirm if the prolonged hospital stay (\u2265 10days) is accurate.", "forms": "MNH09, MNH10", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "03_OutRange_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-014", "editType": "Visit Type Error", "description": "Flags visit types that do not match expected visit types, based on GA at visit. Also flags invalid visit dates (e.g., 07-07-1907).", "instruction": "Please review TYPE_VISIT coding and/or visit dates.", "forms": "MNH04, MNH05, MNH06, MNH08, MNH25, MNH26", "categories": ["Protocol Compliance", "Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-015", "editType": "GSED - Missing Visit Date", "description": "Missing visit date on MNH30, 31, or 32 forms.", "instruction": "Provide missing date in DD-MM-YYYY format.", "forms": "MNH30, MNH31, MNH32", "categories": ["Data Consistency"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-016", "editType": "GSED - Missing Visit Type", "description": "Missing TYPE_VISIT value.", "instruction": "Provide TYPE_VISIT for visit.", "forms": "MNH30, MNH31, MNH32", "categories": ["Data Consistency"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-017", "editType": "GSED - 3-Month Visit Too Early", "description": "Visit completed before 13 weeks.", "instruction": "Ensure visit was between 13-26 weeks for TYPE_VISIT 14.", "forms": "MNH30, MNH31, MNH32", "categories": ["Protocol Compliance"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-018", "editType": "GSED - 3-Month Visit Expected But Not Recorded", "description": "Age suggests a 3-month visit needed.", "instruction": "Confirm correct TYPE_VISIT == 14.", "forms": "MNH30, MNH31, MNH32", "categories": ["Protocol Compliance"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-019", "editType": "GSED - 6-Month Visit Expected But Not Recorded", "description": "Infant age suggests six-month visit expected.", "instruction": "Confirm TYPE_VISIT == 11.", "forms": "MNH30, MNH31, MNH32", "categories": ["Protocol Compliance"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-020", "editType": "GSED - 12-Month Visit Expected But Not Recorded", "description": "Infant age suggests twelve-month visit expected.", "instruction": "Confirm TYPE_VISIT == 12.", "forms": "MNH30, MNH31, MNH32", "categories": ["Protocol Compliance"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-021", "editType": "GSED - 12-Month Visit Completed Late", "description": "12-month visit occurs outside 364\u2013426 days.", "instruction": "Confirm correct TYPE_VISIT == 12.", "forms": "MNH30, MNH31, MNH32", "categories": ["Protocol Compliance"], "study": "PRISMA REMIND", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-022", "editType": "Specimen Collection Date Mismatch", "description": "Flags mismatch between MAT_SPEC_COLLECT_DAT (MNH07) and LBSTDAT (MNH08) when dates differ by \u22651 day.", "instruction": "Verify and reconcile the correct specimen collection date between MNH07 and MNH08. Use clinical records to determine true date.", "forms": "MNH07, MNH08", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-023", "editType": "Test Date is Before Specimen Collection", "description": "Flags any TDAT variables (test dates) in MNH08 that occur before the recorded specimen collection LBSTDAT (VisitDate).", "instruction": "Ensure all lab test dates occur on or after specimen collection. Confirm test timing or correct entry.", "forms": "MNH08", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-024", "editType": "ANC Visit Date After Pregnancy End Date", "description": "Flags any ANC-type visits (TYPE_VISIT 1\u20135, 13) that occur after the pregnancy end date derived from MNH09 delivery records.", "instruction": "Confirm whether the visit date or delivery date is entered incorrectly. Adjust based on actual delivery and visit records.", "forms": "MNH09, MNH01, MNH03, MNH04, MNH05, MNH06, MNH02, MNH07, MNH08, MNH10, MNH11, MNH12, MNH13, MNH14, MNH15, MNH16, MNH17, MNH18, MNH19, MNH20, MNH21, MNH22, MNH23, MNH24, MNH25, MNH26, MNH36", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-025", "editType": "PNC Visit Date Before Pregnancy End Date", "description": "Flags any PNC-type visits (TYPE_VISIT 7\u201312, 14) that occur before the pregnancy end date.", "instruction": "Confirm whether the visit was misclassified or misdated. PNC visits should always follow delivery.", "forms": "MNH09, MNH01, MNH03, MNH04, MNH05, MNH06, MNH02, MNH07, MNH08, MNH10, MNH11, MNH12, MNH13, MNH14, MNH15, MNH16, MNH17, MNH18, MNH19, MNH20, MNH21, MNH22, MNH23, MNH24, MNH25, MNH26, MNH36", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-026", "editType": "Invalid/Missing Visit Date", "description": "Flags records where the visit is marked as complete (status = 1 or 2), but the associated visit date is missing or uses an invalid placeholder (e.g., 1907-07-07). Queries apply to MNH00-MNH20, 25, 26, 36. Note: MNH30-32 date query is nested within protocol compliance and MNH33-35 is nested within G3 reporting/closed dataset workflow.", "instruction": "Please review and enter a valid visit date for all completed visits. Check: MAT_LD_OHOSTDAT if MAT_LD_OHOLOC %in% c(1,88); TRANSFER_OHOENDAT if DEST_DISCHARGE_OHOLOC %in% c(1,2,3,88); MAT_EST_OHOSTDAT if OHOSTDAT_YN == 0; OHOSTDAT if OHOSTDAT_YN == 1; ADMIT_OHOSTDAT if VISIT_FAORRES == 3; ADMIT_OHOENDAT if ADMIT_DSTERM == 1; UNPLANNED_VISDAT if VISDAT_YN == 1; EST_UNPLANNED_VISDAT if VISDAT_YN == 0.", "forms": "MNH09, MNH01, MNH03, MNH04, MNH05, MNH06, MNH02, MNH07, MNH08, MNH10, MNH11, MNH12, MNH13, MNH14, MNH15, MNH16, MNH17, MNH18, MNH19, MNH20, MNH21, MNH22, MNH23, MNH24, MNH25, MNH26, MNH36", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-027", "editType": "Invalid/Missing Delivery Date", "description": "Flags cases where infant ID is recorded but corresponding delivery date is missing or invalid. Checks all 4 possible infant fields in MNH09.", "instruction": "If an infant ID is recorded, ensure the corresponding delivery date is provided and valid.", "forms": "MNH09", "categories": ["Data Consistency", "Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "04_VisitType_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-028", "editType": "MomID Ineligible", "description": "Flags MomIDs with ANC and PNC forms (MNH04-MNH26) that do not meet the enrollment criteria in MNH02.", "instruction": "Review enrollment criteria for this participant.", "forms": "MNH02, ALL FORMS", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-029", "editType": "Duplicate Visit Type", "description": "Flags visit types occurring on the same day for a participant. Applies to forms with a TYPE_VISIT variable.", "instruction": "Confirm visit type and/or visit date accuracy. Confirm participant IDs.", "forms": "ALL APPLICABLE FORMS", "categories": ["Protocol Compliance", "Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-030", "editType": "InfantID Missing From ID", "description": "Flags any form missing an infant ID where it should be present (e.g., MNH11).", "instruction": "Revisit INFANTID column.", "forms": "MNH09, MNH10, MNH11, MNH13, MNH14, MNH15, MNH20, MNH24, MNH36", "categories": ["Data Consistency", "Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-031", "editType": "InfantID Missing Delivery Form", "description": "Flags InfantIDs present in infant PNC forms (MNH13-15) but missing from a delivery form.", "instruction": "Revisit delivery form for these participants.", "forms": "MNH09, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "02_DupID_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-032", "editType": "Provide Ineligibility Criteria", "description": "Participant did not meet criteria, but no exclusion reason provided in MNH00.", "instruction": "Review exclusion criteria variables and provide reason.", "forms": "MNH00", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-033", "editType": "Ineligibility Skip Pattern Error", "description": "Exclusion criteria mismatch: OTHER_IEORRES = 1 but no OTHER_REASON_IEORRES.", "instruction": "Provide reason for exclusion or set OTHER_IEORRES to 0.", "forms": "MNH00", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-034", "editType": "ScrnID Missing Prescreening Form", "description": "Identifies participants who meet enrollment criteria on MNH02 but have no corresponding MNH00 (prescreening) form.", "instruction": "Please verify whether the participant was truly enrolled. If so, ensure the MNH00 form is completed or restored.", "forms": "MNH00, MNH02", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-035", "editType": "Multiple MomIDs for single PregID", "description": "Flags instances where the same PREGID is linked to multiple distinct MOMIDs across forms, indicating inconsistent ID usage.", "instruction": "Confirm which MOMID is valid for the given PREGID. Update the incorrect records accordingly to maintain consistency.", "forms": "ALL FORMS", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": ""}, {"id": "Q-036", "editType": "Maternal age below minimum enrollment age", "description": "Flags participants whose calculated or estimated maternal age at enrollment is below the site-specific minimum age requirement.", "instruction": "Review the participant's date of birth (BRTHDAT) or estimated age (ESTIMATED_AGE) and confirm age eligibility according to the site protocol. Correct any data entry errors or provide clarification if the participant meets an approved exception.", "forms": "MNH00", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": "Ghana and Zambia: minimum 15 years. India-CMC and India-SAS: minimum 18 years."}, {"id": "Q-037", "editType": "Confirm maternal assent and guardian consent", "description": "Flags participants aged 15\u201317 in Ghana and Zambia who do not have documented maternal assent and/or legal guardian consent in MNH00.", "instruction": "Review ASSNT_YN_DSDECOD and CON_LAR_YN_DSDECOD. Confirm that maternal assent and guardian consent were obtained and documented according to the site protocol.", "forms": "MNH00", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": "Applies to Ghana and Zambia."}, {"id": "Q-038", "editType": "Confirm age eligibility or emancipated minor status", "description": "Flags participants younger than 18 years in Kenya and Pakistan who do not have documented maternal assent or legal guardian consent.", "instruction": "Confirm whether the participant meets the site's age eligibility requirements, including provisions for emancipated minors. Verify consent documentation.", "forms": "MNH00", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": "Participants with ASSNT_YN_DSDECOD = 1 or CON_LAR_YN_DSDECOD = 1 are excluded from this query."}, {"id": "Q-039", "editType": "Confirm maternal age at enrollment", "description": "Flags participants whose maternal age cannot be calculated from the recorded date of birth or estimated age.", "instruction": "Review BRTHDAT and ESTIMATED_AGE in MNH00. Confirm the participant's age at screening and provide or correct the appropriate information.", "forms": "MNH00", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": "Default dates are excluded from age calculations."}, {"id": "Q-040", "editType": "Age at marriage exceeds maternal age at enrollment", "description": "Flags participants whose reported age at marriage (MARITAL_AGE) exceeds their calculated or estimated maternal age at enrollment.", "instruction": "Review MARITAL_AGE in MNH03 and BRTHDAT or ESTIMATED_AGE in MNH00. Confirm the correct ages and update any inaccurate values.", "forms": "MNH00, MNH03", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "05_MissingEnrollCrit_PRISMA_4a_Dataquery.R", "notes": "Maternal age is calculated using a valid date of birth or estimated age."}, {"id": "Q-041", "editType": "Missing MNH Form", "description": "Flags instances of missing MNH form visits for enrolled participants who have passed the due window.", "instruction": "Confirm if the participant is still enrolled; if yes, provide missing form or explanation.", "forms": "MNH01-08, 25, 26, 36", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "06_Missing_Forms_PRISMA_4a_Dataquery.R", "notes": "Currently we check MNH01, 02, 03, 04, 05, 06, 07, 08, 25, 26 and 36 for compulsory and required visits"}, {"id": "Q-042", "editType": "Inconsistencies Between LMP GA and US GA", "description": "Difference between ultrasound and LMP gestational age >50 days.", "instruction": "Confirm GA values, DOB, sex, and units.", "forms": "MNH01, MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-043", "editType": "Inaccurate EDD", "description": "Difference between expected EDD and calculated EDD is >14 days.", "instruction": "Confirm US_EDD_BRTHDAT_FTS accuracy and visit dates.", "forms": "MNH01", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-044", "editType": "Inconsistencies Between LMP EDD and US EDD", "description": "Difference between US EDD and LMP EDD >100 days for same pregnancy.", "instruction": "Confirm all dates are accurate. Confirm day of last menstrual period if possible.", "forms": "MNH01, MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-045", "editType": "Participant GA \u226548 Weeks, No Birth Outcome", "description": "Participant >48 weeks gestation but no MNH04 or MNH09 outcome.", "instruction": "Confirm birth outcome with participant or close out.", "forms": "MNH04, MNH09", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-046", "editType": "Inconsistent L&D - Failed to Progress, No Labor Recorded", "description": "Failure to progress indicated but no labor recorded.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-047", "editType": "Inconsistent L&D - Post-term Indication, GA < 41 Weeks", "description": "Post-term induction noted but GA < 41 weeks.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-048", "editType": "Inconsistent L&D - HIV Indication, No HIV Diagnosis", "description": "PMTCT indicated but no HIV diagnosis recorded.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-049", "editType": "Inconsistent L&D - Vaginal Delivery, No Labor Recorded", "description": "Vaginal delivery recorded but labor not recorded.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-050", "editType": "Inconsistent L&D - Multiple Birth C-Section Before Vaginal", "description": "C-section before vaginal delivery for multiples.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-051", "editType": "Inconsistent L&D - Labor After Delivery", "description": "Labor time is later than delivery time.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "To be restarted"}, {"id": "Q-052", "editType": "Inconsistent L&D - Membrane Rupture After Delivery", "description": "Membrane rupture time later than delivery time.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "To be restarted"}, {"id": "Q-053", "editType": "Inconsistent L&D - Failed Induction, Labor Not Induced", "description": "Failed induction indicated but no labor induced.", "instruction": "Check variables in L&D tab; correct or provide context.", "forms": "MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "On hold", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": "TBD"}, {"id": "Q-054", "editType": "Missing GA Variable", "description": "Flags expected gestational age (GA) variables (US_GA_WKS_AGE_FTS1-4, US_GA_DAYS_AGE_FTS1-4, CAL_GA_WKS_AGE_FTS1-4, CAL_GA_DAYS_AGE_FTS1-4) based on fetus count.", "instruction": "Ensure all expected GA variables corresponding to the number of fetuses are filled in. Default values (-99) are flagged as missing and must be fixed.", "forms": "MNH01", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-055", "editType": "Missing Fetus Count", "description": "Flags records where fetus count is missing or \u2264 0 when fetal heart rate (FHR) can be visualized.", "instruction": "Review and enter a valid fetus count (FETUS_CT_PERES_US). This value must be greater than 0 for all completed visits.", "forms": "MNH01", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-056", "editType": "Inconsistent Fetus Count", "description": "Flags cases where FETUS_CT_PERES_US differs across visits for the same MomID and PregID.", "instruction": "Ensure the fetus count is consistent across all visits for a pregnancy. Review visit data and correct discrepancies.", "forms": "MNH01", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-057", "editType": "Inconsistent Birth/Fetus", "description": "Flags cases where the number of fetuses on the ultrasound form (FETUS_CT_PERES_US) does not match the number of infants recorded on the delivery form (INFANTS_FAORRES).", "instruction": "Review ultrasound and delivery records for the pregnancy. Provide context if rare cases occur.", "forms": "MNH01, MNH09", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-058", "editType": "Cesarean Error: No Previous Preg", "description": "Flags when PH_PREV_RPORRES = 0 and any CS indicators are positive (CESARIAN_RPORRES = 1 OR PL_CESARIAN_PROCCUR = 1 OR UNPL_CESARIAN_PROCCUR = 1).", "instruction": "If there was no prior pregnancy, CS-related flags for prior CS must be 0/not present.", "forms": "MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-059", "editType": "Cesarean Error: Ces!=1 Plan/Unplan=1", "description": "Flags when CESARIAN_RPORRES != 1 (or missing) but either PL_CESARIAN_PROCCUR = 1 or UNPL_CESARIAN_PROCCUR = 1.", "instruction": "If a cesarean did not occur, planned/unplanned CS flags cannot be 1.", "forms": "MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-060", "editType": "Cesarean Error: Plan and Unplan=1", "description": "Flags when CESARIAN_RPORRES = 1 and PL_CESARIAN_PROCCUR = 1 and UNPL_CESARIAN_PROCCUR = 1 with PH_PREVN_RPORRES <= 1.", "instruction": "A CS cannot be both planned and unplanned for moms with one previous pregnancy.", "forms": "MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-061", "editType": "Cesarean Error: Missing/Invalid", "description": "3 Flags: (i) PH_PREV_RPORRES=1 & CESARIAN_RPORRES missing/55; (ii) CS=1 & plan/unplan not in {0,1,99}; (iii) CS=1 & both plan and unplan = 0.", "instruction": "When a previous pregnancy is reported, CS status and valid plan/unplan fields (0=No, 1=Yes, 99=Unknown) must be recorded.", "forms": "MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "07_EddGA_PRiSMA4a_Dataquery.R", "notes": ""}, {"id": "Q-062", "editType": "Size for gestational age either <0.5 or >99.5 percentile", "description": "Pull any size for gestational age <0.5 or >99.5 percentiles using INTERGROWTH standards.", "instruction": "Review birth weight and/or gestational age at birth.", "forms": "MNH09, MNH11", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2024", "fileName": "08_Infant_Delivery_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-063", "editType": "Missing signs of life: <Variable Name>", "description": "Flags livebirths or stillbirths (BIRTH_DSTERM = 1 or 2) in MNH09/MNH11 where signs of life variables are missing or invalid (not 0, 1, or 99).", "instruction": "Verify and complete missing signs of life assessments (BREATH_FAIL_CEOCCUR, CRY_CEOCCUR, FHR_VSTAT, MACER_CEOCCUR, CORD_PULS_CEOCCUR).", "forms": "MNH09, MNH11", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2026", "fileName": "08_Infant_Delivery_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-064", "editType": "Invalid Visit After Infant Death", "description": "New visit occurs after reported infant death.", "instruction": "Review visit dates for infant reported as alive after death.", "forms": "MNH13-15, MNH24", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-065", "editType": "Invalid Visit After Stillbirth", "description": "New visit occurs after reported stillbirth.", "instruction": "Review visit dates where stillbirth reported.", "forms": "MNH13-15, MNH24", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-066", "editType": "PregID Missing Closeout Date", "description": "Checks if CLOSE_DSSTDAT is missing or has a placeholder date (1907-07-07, 2007-07-07, 1905-05-05).", "instruction": "Verify and enter a valid closeout date in the MNH23 form.", "forms": "MNH23", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-067", "editType": "PregID Missing Fetal Loss Date", "description": "Checks if FETAL_LOSS_DSSTDAT is missing for pregnancies with FETAL_LOSS_DSDECOD values 1 or 2.", "instruction": "Verify and enter a valid fetal loss date in the MNH04 form.", "forms": "MNH04", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-068", "editType": "1-year Followup Missing MNH04/09 Form", "description": "If CLOSE_DSDECOD == 1 but no delivery or fetal loss record is found in MNH04 or MNH09.", "instruction": "Check and ensure MNH04 or MNH09 data is entered for the pregnancy fetal loss.", "forms": "MNH04, MNH09, MNH23", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-069", "editType": "42days Followup Missing MNH04/09 Form", "description": "If CLOSE_DSDECOD == 2 but no delivery or fetal loss record is found in MNH04 or MNH09.", "instruction": "Check and ensure MNH04 or MNH09 data is entered for the pregnancy.", "forms": "MNH04, MNH09, MNH23", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-070", "editType": "1yr Followup: Closeout Too Soon", "description": "For CLOSE_DSDECOD == 1, ensures that closeout date is at least 365 days after delivery.", "instruction": "Review and correct the closeout date or delivery date in MNH23/MNH09 forms.", "forms": "MNH09, MNH23", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-071", "editType": "42days Followup: Closeout Too Soon", "description": "For CLOSE_DSDECOD == 2, ensures that closeout date is at least 42 days after fetal loss.", "instruction": "Review and correct the closeout date or fetal loss date in MNH23/MNH04 forms.", "forms": "MNH04, MNH23", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-072", "editType": "PregID MNH37 Missing COD", "description": "Ensures that FINAL_MAT_CS is not missing or coded as 55/77 when VA_TYPE == 1 or VA_COMPL_FORM == 1.", "instruction": "Complete the Cause of Death (COD) field on MNH37 for maternal deaths.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-073", "editType": "InfantID MNH37 Missing COD", "description": "Ensures that FINAL_INF_CS is not missing or coded as 55/77 when VA_TYPE == 2 or VA_COMPL_FORM in (2,3).", "instruction": "Complete the Cause of Death (COD) field on MNH37 for infant deaths.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-074", "editType": "Specify Other Inf COD", "description": "If FINAL_INF_CS == 18 (Other), checks if FINAL_INF_OTHR_SPFY_CS is missing.", "instruction": "Provide COD in the 'Specify Other Infant COD'.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-075", "editType": "Specify Other Mat COD", "description": "If FINAL_MAT_CS == 17 (Other), checks if FINAL_MAT_OTHR_SPFY_CS is missing.", "instruction": "Provide COD in the 'Specify Other Maternal COD'.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-076", "editType": "Review Mat Death Coded As 'Other' (17)", "description": "If FINAL_MAT_CS == 17 but FINAL_MAT_OTHR_SPFY_CS contains a valid known cause.", "instruction": "Review the COD coding - consider assigning a more specific code instead of 'Other' on MNH37.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-077", "editType": "Review Inf Death Coded As 'Other' (18)", "description": "If FINAL_INF_CS == 18 but FINAL_INF_OTHR_SPFY_CS contains a valid known cause.", "instruction": "Review the COD coding - consider assigning a more specific code instead of 'Other' on MNH37.", "forms": "MNH37", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-078", "editType": "Missing death date", "description": "List all instances and forms where death was indicated but no death date.", "instruction": "Provide missing death date where death is indicated.", "forms": "ALL FORMS", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-079", "editType": "Mom dead then alive", "description": "List instances where a completed visit occurred after death date.", "instruction": "No visits should be completed after death date. Double check the accuracy of death date.", "forms": "ALL FORMS", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-080", "editType": "Death Date Entered, Status Not Indicated", "description": "Flags records where a valid maternal death date was entered, but the associated death status variable was missing or incorrect.", "instruction": "Please verify whether the maternal death was intentional. If so, update the corresponding status field.", "forms": "ALL FORMS", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "09_Mortality_PRISMA4a_Dataquery.R", "notes": ""}, {"id": "Q-081", "editType": "Visit Date is the Same as EDD", "description": "Ultrasound visit date equals Estimated Due Date.", "instruction": "Correct and input valid date data.", "forms": "MNH01", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-082", "editType": "Size for Gestational Age Out of Range", "description": "Infant size for gestational age <0.5 or >99.5 percentile.", "instruction": "Review birth weight and/or GA at birth.", "forms": "MNH09, MNH11", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-083", "editType": "Confirm Maternal Weight Change", "description": "Maternal weight loss >10kg or gain >15kg between visits.", "instruction": "Review weights to ensure units are correct and values are true.", "forms": "MNH05", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-084", "editType": "Confirm Infant Weight Change", "description": "Infant weight gain/loss outside expected thresholds by visit (e.g., PNC0 -> PNC1: \u00b1300g).", "instruction": "Review infant weights for unit and accuracy.", "forms": "MNH11, MNH13-15", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-085", "editType": "Decreasing Infant Length", "description": "Infant length decreases by >0.5cm between consecutive visits.", "instruction": "Review measured lengths in both visits.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-086", "editType": "Infant Length for Weight (WFL) Out of Range", "description": "Identifies adverse outcomes based on WHO standards (Stunting, Wasting, Underweight, Overweight).", "instruction": "Confirm lengths, weight, DOB, and sex. Confirm units.", "forms": "MNH11, MNH13-15", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-087", "editType": "Infant Length for Age (LAZ) Out of Range", "description": "Flags extreme LAZ scores (-5 to +5).", "instruction": "Confirm length, DOB, and sex. Confirm units.", "forms": "MNH11, MNH13-15", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-088", "editType": "Infant Weight for Age (WAZ) Out of Range", "description": "Flags extreme WAZ scores (-5 to +5).", "instruction": "Confirm weight, DOB, and sex. Confirm units.", "forms": "MNH11, MNH13-15", "categories": ["Valid Range Checks"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-089", "editType": "MST: Single Measurement with 2 Staff", "description": "Two staff present but only one MST recorded.", "instruction": "Provide second measurement.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-090", "editType": "MST: Two Measurements with 1 Staff", "description": "One staff present but two MST measurements recorded.", "instruction": "Only one measurement should exist.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-091", "editType": "MST: Missing Measurement", "description": "One staff present but no MST recorded.", "instruction": "Provide missing MST value.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-092", "editType": "MST: Both MSTs Missing", "description": "Two staff present but no MST recorded.", "instruction": "Provide missing MSTs.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-093", "editType": "MST: Third Measurement Required", "description": "MSTs differ by 3 or more but no third taken.", "instruction": "Provide third MST measurement.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-094", "editType": "MST_DIFF3 Invalid Data", "description": "MST_DIFF3 incorrectly entered.", "instruction": "Ensure MST_DIFF3 == 1 when required.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-095", "editType": "BILI: Single Measurement with 2 Staff", "description": "Two staff present but only one BILI recorded.", "instruction": "Provide second BILI measurement.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-096", "editType": "BILI: Two Measurements with 1 Staff", "description": "One staff present but two BILI measurements recorded.", "instruction": "Only one measurement should exist.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-097", "editType": "BILI: Third Measurement Required", "description": "BILI differs by 2 or more but no third recorded.", "instruction": "Provide third BILI measurement.", "forms": "MNH11, MNH13-15", "categories": ["Protocol Compliance"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-098", "editType": "BILI: Missing Measurement", "description": "One staff present but no BILI recorded.", "instruction": "Provide missing BILI value.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-099", "editType": "BILI: Both BILIs Missing", "description": "Two staff present but no BILI recorded.", "instruction": "Provide missing BILI measurements.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}, {"id": "Q-100", "editType": "BILI_DIFF2 Invalid Data", "description": "BILI_DIFF2 incorrectly entered.", "instruction": "Ensure BILI_DIFF2 == 1 when required.", "forms": "MNH11, MNH13-15", "categories": ["Data Consistency"], "study": "PRISMA MNH", "responsible": "Precious", "status": "In use", "lastUpdated": "2025", "fileName": "10_Anthropometry_4a_Dataquery.R", "notes": ""}];
const DEFAULT_ISSUES = [{"id": "ISS-001", "title": "Placeholder date 1907-07-07 triggering false Visit Type Errors", "relatedQuery": "Visit Type Error", "formOrScript": "04_VisitType_PRiSMA4a_Dataquery.R", "study": "PRISMA MNH", "status": "Resolved", "reportedBy": "Precious", "dateRaised": "2026-11-12", "dateResolved": "2026-11-18", "description": "Completed MNH04 visits with missing visit dates were defaulting to 1907-07-07 and triggering both Visit Type Error and Invalid/Missing Visit Date.", "resolution": "Updated site instructions to filter out default dates before running GA-based visit type checks."}, {"id": "ISS-002", "title": "Hospital stay >= 10 days flagging planned C-section transfers", "relatedQuery": "Hospital Stay >= 10 Days", "formOrScript": "MNH09, MNH10", "study": "PRISMA MNH", "status": "Open", "reportedBy": "Precious", "dateRaised": "2026-12-08", "dateResolved": "", "description": "Several records show prolonged stays due to delayed transfer date entry on MNH10 rather than true 10+ day admissions.", "resolution": ""}];
const CATEGORIES = ["All", "Data Formatting", "Data Consistency", "Protocol Compliance", "Valid Range Checks"];

let queries = JSON.parse(localStorage.getItem("qv_queries_v4") || "null") || DEFAULT_QUERIES;
let issues = JSON.parse(localStorage.getItem("qv_issues_v4") || "null") || DEFAULT_ISSUES;
let activeTab = "catalog";
let activeCat = "All";
let viewMode = "cards";

function badgeClass(cat) {
  const c = cat.toLowerCase();
  if (c.includes("format")) return "b-fmt";
  if (c.includes("consist")) return "b-con";
  if (c.includes("protocol")) return "b-pro";
  if (c.includes("range")) return "b-rng";
  return "b-neutral";
}

function statusClass(s) {
  if (s === "Resolved") return "b-res";
  if (s === "Investigating") return "b-inv";
  return "b-open";
}

function initFilters() {
  const pills = document.getElementById("categoryPills");
  pills.innerHTML = CATEGORIES.map(c => `<button class="pill ${c===activeCat?'active':''}" onclick="setCat('${c}')">${c}</button>`).join("");
  const scripts = [...new Set(queries.map(q => q.fileName).filter(Boolean))].sort();
  document.getElementById("scriptFilter").innerHTML = `<option value="All">All R Scripts</option>` + scripts.map(s => `<option value="${s}">${s}</option>`).join("");
  const studies = [...new Set(queries.map(q => q.study).filter(Boolean))].sort();
  document.getElementById("studyFilter").innerHTML = `<option value="All">All Studies</option>` + studies.map(s => `<option value="${s}">${s}</option>`).join("");
}

function setCat(c) { activeCat = c; initFilters(); renderCatalog(); }

function switchTab(tab) {
  activeTab = tab;
  document.getElementById("catalogSection").classList.toggle("hidden", tab !== "catalog");
  document.getElementById("issuesSection").classList.toggle("hidden", tab !== "issues");
  document.getElementById("tabCatalogBtn").classList.toggle("active", tab === "catalog");
  document.getElementById("tabIssuesBtn").classList.toggle("active", tab === "issues");
  document.getElementById("viewToggleBtn").classList.toggle("hidden", tab !== "catalog");
  document.getElementById("addPrimaryBtn").textContent = tab === "catalog" ? "+ Add Query" : "+ Log Issue";
}

function toggleView() {
  viewMode = viewMode === "cards" ? "table" : "cards";
  document.getElementById("viewToggleBtn").textContent = viewMode === "cards" ? "Table View" : "Card View";
  renderCatalog();
}

function copyText(txt) {
  navigator.clipboard.writeText(txt).catch(()=>{});
}

function getFilteredQueries() {
  const q = document.getElementById("searchInput").value.toLowerCase();
  const sc = document.getElementById("scriptFilter").value;
  const st = document.getElementById("studyFilter").value;
  const sta = document.getElementById("statusFilter").value;
  return queries.filter(item => {
    if (activeCat !== "All" && !item.categories.includes(activeCat)) return false;
    if (sc !== "All" && item.fileName !== sc) return false;
    if (st !== "All" && item.study !== st) return false;
    if (sta !== "All" && item.status !== sta) return false;
    if (q) {
      const hay = `${item.id} ${item.editType} ${item.description} ${item.instruction} ${item.forms} ${item.fileName} ${item.notes}`.toLowerCase();
      if (!hay.includes(q)) return false;
    }
    return true;
  });
}

function renderCatalog() {
  document.getElementById("catalogCount").textContent = queries.length;
  const list = getFilteredQueries();
  const el = document.getElementById("catalogContainer");
  if (!list.length) { el.innerHTML = `<p style="color:var(--muted)">No matching queries found.</p>`; return; }
  if (viewMode === "table") {
    el.innerHTML = `<table><thead><tr><th>ID</th><th>Edit Type</th><th>Category</th><th>Forms</th><th>Description</th><th>Study</th><th>Status</th><th>R Script</th><th>Actions</th></tr></thead><tbody>` +
      list.map(i => `<tr>
        <td><b>${i.id}</b></td>
        <td><b>${i.editType}</b></td>
        <td>${i.categories.map(c=>`<span class="badge ${badgeClass(c)}">${c}</span>`).join(" ")}</td>
        <td>${i.forms}</td>
        <td>${i.description}<div style="color:#475569;margin-top:4px;"><i>Instruction:</i> ${i.instruction}</div></td>
        <td>${i.study}</td>
        <td><span class="badge ${i.status==='In use'?'b-res':'b-inv'}">${i.status}</span></td>
        <td style="font-family:monospace;font-size:11px;">${i.fileName}</td>
        <td><button class="mini-btn" onclick="editQuery('${i.id}')">Edit</button></td>
      </tr>`).join("") + `</tbody></table>`;
  } else {
    el.innerHTML = `<div class="grid">` + list.map(i => `<div class="card">
      <div class="card-top">
        <div>
          <div class="qid">${i.id} · ${i.study} · ${i.lastUpdated}</div>
          <div class="title">${i.editType}</div>
        </div>
        <span class="badge ${i.status==='In use'?'b-res':'b-inv'}">${i.status}</span>
      </div>
      <div class="badges">${i.categories.map(c=>`<span class="badge ${badgeClass(c)}">${c}</span>`).join("")}<span class="badge b-neutral">${i.forms.length > 32 ? i.forms.slice(0,32)+"…" : i.forms}</span></div>
      <div class="desc">${i.description}</div>
      <div class="instr"><strong>Site Instruction:</strong> ${i.instruction}</div>
      ${i.notes ? `<div class="desc" style="font-size:12px;color:#475569"><strong>Note:</strong> ${i.notes}</div>` : ""}
      <div class="meta">
        <span><b>File:</b> ${i.fileName}</span>
        <span><b>Owner:</b> ${i.responsible}</span>
      </div>
      <div class="card-actions">
        <button class="mini-btn" onclick="editQuery('${i.id}')">Edit</button>
        <button class="mini-btn" onclick="copyText('${i.instruction.replace(/'/g,"\'")}')">Copy Instruction</button>
        <button class="mini-btn" onclick="copyText('${i.fileName}')">Copy R Script</button>
      </div>
    </div>`).join("") + `</div>`;
  }
}

function renderIssues() {
  document.getElementById("issuesCount").textContent = issues.length;
  const q = document.getElementById("issueSearch").value.toLowerCase();
  const st = document.getElementById("issueStatusFilter").value;
  const list = issues.filter(i => {
    if (st !== "All" && i.status !== st) return false;
    if (q && !`${i.id} ${i.title} ${i.relatedQuery} ${i.formOrScript} ${i.description} ${i.resolution}`.toLowerCase().includes(q)) return false;
    return true;
  });
  const el = document.getElementById("issuesContainer");
  if (!list.length) { el.innerHTML = `<p style="color:var(--muted)">No issues match your filter.</p>`; return; }
  el.innerHTML = list.map((i, idx) => `<div class="card">
    <div class="card-top">
      <div>
        <div class="qid">${i.id} · Raised ${i.dateRaised} ${i.dateResolved ? '· Resolved '+i.dateResolved : ''}</div>
        <div class="title">${i.title}</div>
      </div>
      <span class="badge ${statusClass(i.status)}">${i.status}</span>
    </div>
    <div class="badges"><span class="badge b-neutral">${i.study}</span><span class="badge b-fmt">${i.relatedQuery}</span><span class="badge b-neutral">${i.formOrScript}</span></div>
    <div class="desc">${i.description}</div>
    ${i.resolution ? `<div class="instr" style="border-color:#15803d;background:#f0fdf4;"><strong>Resolution:</strong> ${i.resolution}</div>` : ""}
    <div class="meta"><span><b>Reported by:</b> ${i.reportedBy}</span></div>
    <div class="card-actions">
      <button class="mini-btn" onclick="editIssue('${i.id}')">Edit</button>
      ${i.status !== 'Resolved' ? `<button class="mini-btn" onclick="markResolved('${i.id}')">Mark Resolved</button>` : ""}
    </div>
  </div>`).join("");
}

function markResolved(id) {
  const note = prompt("Enter resolution note (optional):", "");
  const item = issues.find(x => x.id === id);
  if (item) {
    item.status = "Resolved";
    item.dateResolved = new Date().toISOString().slice(0,10);
    if (note) item.resolution = note;
    localStorage.setItem("qv_issues_v4", JSON.stringify(issues));
    renderIssues();
  }
}

function openModal() {
  if (activeTab === "catalog") {
    document.getElementById("queryModalTitle").textContent = "Add New Query";
    document.getElementById("qEditId").value = "";
    document.getElementById("qEditType").value = "";
    document.getElementById("qDesc").value = "";
    document.getElementById("qInstr").value = "";
    document.getElementById("qCat").value = "Data Formatting";
    document.getElementById("qStudy").value = "PRISMA MNH";
    document.getElementById("qForms").value = "";
    document.getElementById("qFile").value = "";
    document.getElementById("qResp").value = "Precious";
    document.getElementById("qStatus").value = "In use";
    document.getElementById("qNotes").value = "";
    document.getElementById("qDeleteBtn").classList.add("hidden");
    document.getElementById("queryModal").classList.remove("hidden");
  } else {
    document.getElementById("issueModalTitle").textContent = "Log New Issue";
    document.getElementById("iEditId").value = "";
    document.getElementById("iTitle").value = "";
    document.getElementById("iQuery").value = "";
    document.getElementById("iForm").value = "";
    document.getElementById("iStudy").value = "PRISMA MNH";
    document.getElementById("iStatus").value = "Open";
    document.getElementById("iBy").value = "Precious";
    document.getElementById("iDate").value = new Date().toISOString().slice(0,10);
    document.getElementById("iDateResolved").value = "";
    document.getElementById("iDesc").value = "";
    document.getElementById("iRes").value = "";
    document.getElementById("iDeleteBtn").classList.add("hidden");
    document.getElementById("issueModal").classList.remove("hidden");
  }
}

function editQuery(id) {
  const item = queries.find(q => q.id === id);
  if (!item) return;
  document.getElementById("queryModalTitle").textContent = `Edit Query (${item.id})`;
  document.getElementById("qEditId").value = item.id;
  document.getElementById("qEditType").value = item.editType || "";
  document.getElementById("qDesc").value = item.description || "";
  document.getElementById("qInstr").value = item.instruction || "";
  document.getElementById("qCat").value = (item.categories && item.categories[0]) || "Data Formatting";
  document.getElementById("qStudy").value = item.study || "";
  document.getElementById("qForms").value = item.forms || "";
  document.getElementById("qFile").value = item.fileName || "";
  document.getElementById("qResp").value = item.responsible || "";
  document.getElementById("qStatus").value = item.status || "In use";
  document.getElementById("qNotes").value = item.notes || "";
  document.getElementById("qDeleteBtn").classList.remove("hidden");
  document.getElementById("queryModal").classList.remove("hidden");
}

function deleteQuery() {
  const id = document.getElementById("qEditId").value;
  if (!id || !confirm(`Delete query ${id}?`)) return;
  queries = queries.filter(q => q.id !== id);
  localStorage.setItem("qv_queries_v4", JSON.stringify(queries));
  initFilters(); renderCatalog(); closeModals();
}

function editIssue(id) {
  const item = issues.find(x => x.id === id);
  if (!item) return;
  document.getElementById("issueModalTitle").textContent = `Edit Issue (${item.id})`;
  document.getElementById("iEditId").value = item.id;
  document.getElementById("iTitle").value = item.title || "";
  document.getElementById("iQuery").value = item.relatedQuery || "";
  document.getElementById("iForm").value = item.formOrScript || "";
  document.getElementById("iStudy").value = item.study || "";
  document.getElementById("iStatus").value = item.status || "Open";
  document.getElementById("iBy").value = item.reportedBy || "";
  document.getElementById("iDate").value = item.dateRaised || "";
  document.getElementById("iDateResolved").value = item.dateResolved || "";
  document.getElementById("iDesc").value = item.description || "";
  document.getElementById("iRes").value = item.resolution || "";
  document.getElementById("iDeleteBtn").classList.remove("hidden");
  document.getElementById("issueModal").classList.remove("hidden");
}

function deleteIssue() {
  const id = document.getElementById("iEditId").value;
  if (!id || !confirm(`Delete issue ${id}?`)) return;
  issues = issues.filter(x => x.id !== id);
  localStorage.setItem("qv_issues_v4", JSON.stringify(issues));
  renderIssues(); closeModals();
}

function closeModals() {
  document.getElementById("queryModal").classList.add("hidden");
  document.getElementById("issueModal").classList.add("hidden");
}

function saveQuery() {
  const editId = document.getElementById("qEditId").value;
  const payload = {
    editType: document.getElementById("qEditType").value || "Untitled Check",
    description: document.getElementById("qDesc").value,
    instruction: document.getElementById("qInstr").value,
    categories: [document.getElementById("qCat").value],
    study: document.getElementById("qStudy").value,
    forms: document.getElementById("qForms").value || "ALL FORMS",
    fileName: document.getElementById("qFile").value,
    responsible: document.getElementById("qResp").value,
    status: document.getElementById("qStatus").value,
    lastUpdated: new Date().getFullYear().toString(),
    notes: document.getElementById("qNotes").value
  };
  if (editId) {
    const idx = queries.findIndex(q => q.id === editId);
    if (idx !== -1) queries[idx] = { ...queries[idx], ...payload };
  } else {
    const nextNum = queries.reduce((m, q) => Math.max(m, parseInt(q.id.replace("Q-", ""), 10) || 0), 0) + 1;
    queries.unshift({ id: `Q-${String(nextNum).padStart(3, "0")}`, ...payload });
  }
  localStorage.setItem("qv_queries_v4", JSON.stringify(queries));
  initFilters(); renderCatalog(); closeModals();
}

function saveIssue() {
  const editId = document.getElementById("iEditId").value;
  const st = document.getElementById("iStatus").value;
  const manualResolved = document.getElementById("iDateResolved").value;
  const payload = {
    title: document.getElementById("iTitle").value || "Untitled Issue",
    relatedQuery: document.getElementById("iQuery").value || "General",
    formOrScript: document.getElementById("iForm").value || "—",
    study: document.getElementById("iStudy").value,
    status: st,
    reportedBy: document.getElementById("iBy").value,
    dateRaised: document.getElementById("iDate").value,
    dateResolved: st === "Resolved" ? (manualResolved || new Date().toISOString().slice(0,10)) : manualResolved,
    description: document.getElementById("iDesc").value,
    resolution: document.getElementById("iRes").value
  };
  if (editId) {
    const idx = issues.findIndex(x => x.id === editId);
    if (idx !== -1) issues[idx] = { ...issues[idx], ...payload };
  } else {
    const nextNum = issues.reduce((m, x) => Math.max(m, parseInt(x.id.replace("ISS-", ""), 10) || 0), 0) + 1;
    issues.unshift({ id: `ISS-${String(nextNum).padStart(3, "0")}`, ...payload });
  }
  localStorage.setItem("qv_issues_v4", JSON.stringify(issues));
  renderIssues(); closeModals();
}

function download(name, content, type) {
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([content], {type}));
  a.download = name; a.click();
}

function exportJSON() {
  if (activeTab === "catalog") download("queryvault_catalog.json", JSON.stringify(queries, null, 2), "application/json");
  else download("queryvault_issues.json", JSON.stringify(issues, null, 2), "application/json");
}

function exportCSV() {
  const data = activeTab === "catalog" ? queries : issues;
  const keys = Object.keys(data[0] || {});
  const esc = v => `"${String(Array.isArray(v)?v.join(', '):(v||'')).replace(/"/g,'""')}"`;
  const csv = [keys.join(","), ...data.map(r => keys.map(k => esc(r[k])).join(","))].join("\n");
  download(activeTab === "catalog" ? "queryvault_catalog.csv" : "queryvault_issues.csv", csv, "text/csv");
}

initFilters();
renderCatalog();
renderIssues();
</script>
</body>
</html>
