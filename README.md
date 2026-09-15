<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>New Client Intake — Amanda Montgomery Insurance</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --teal: #2C4A47; --teal-lt: #3a5e5a; --gold: #B8832A; --gold-lt: #d4a04e;
    --cream: #FAFAF8; --white: #ffffff; --text: #1e2d2c; --muted: #6b7e7c;
    --border: #dde4e3;
  }
  body { font-family: 'Inter', sans-serif; background: var(--cream); color: var(--text); font-size: 15px; line-height: 1.6; }
  .header { background: var(--teal); padding: 28px 40px 24px; text-align: center; }
  .header-name { font-family: 'Playfair Display', serif; font-style: italic; font-weight: 400; font-size: 2.6rem; color: var(--white); letter-spacing: 0.5px; line-height: 1.1; }
  .header-title { font-family: 'Inter', sans-serif; font-size: 0.72rem; font-weight: 500; letter-spacing: 2.5px; text-transform: uppercase; color: var(--gold-lt); margin-top: 6px; }
  .header-divider { width: 40px; height: 1.5px; background: var(--gold); margin: 14px auto 0; }
  .intro-band { background: var(--white); border-bottom: 1px solid var(--border); padding: 28px 40px; max-width: 760px; margin: 0 auto; }
  .intro-band p { color: var(--muted); font-size: 0.93rem; line-height: 1.75; }
  .intro-band strong { color: var(--teal); font-weight: 600; }
  .privacy-note { display: flex; align-items: flex-start; gap: 10px; background: #f0f5f4; border-left: 3px solid var(--gold); padding: 12px 16px; border-radius: 0 6px 6px 0; margin-top: 16px; font-size: 0.87rem; color: var(--teal); }
  .privacy-note .lock { font-size: 1rem; flex-shrink: 0; margin-top: 1px; }
  .container { max-width: 760px; margin: 0 auto; padding: 0 0 60px; }
  .section-card { background: var(--white); border: 1px solid var(--border); border-radius: 10px; margin: 24px 40px 0; overflow: hidden; }
  .section-header { background: var(--teal); padding: 14px 24px; display: flex; align-items: center; gap: 10px; }
  .section-header h2 { font-family: 'Playfair Display', serif; font-size: 1.05rem; font-weight: 600; color: var(--white); letter-spacing: 0.2px; }
  .section-badge { font-size: 0.68rem; font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase; color: var(--gold-lt); background: rgba(255,255,255,0.1); padding: 2px 8px; border-radius: 20px; margin-left: auto; }
  .section-body { padding: 24px; }
  .field-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 18px 20px; }
  .field-grid .full { grid-column: 1 / -1; }
  .field { display: flex; flex-direction: column; gap: 5px; }
  label { font-size: 0.78rem; font-weight: 600; letter-spacing: 0.8px; text-transform: uppercase; color: var(--muted); }
  label .req { color: var(--gold); margin-left: 2px; }
  input[type="text"], input[type="date"], input[type="number"], select, textarea {
    width: 100%; padding: 10px 13px; border: 1.5px solid var(--border); border-radius: 7px;
    font-family: 'Inter', sans-serif; font-size: 0.92rem; color: var(--text); background: var(--white);
    transition: border-color 0.15s, box-shadow 0.15s; appearance: none; -webkit-appearance: none;
  }
  input:focus, select:focus, textarea:focus { outline: none; border-color: var(--gold); box-shadow: 0 0 0 3px rgba(184,131,42,0.12); }
  input::placeholder, textarea::placeholder { color: #b0bcbb; }
  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%236b7e7c' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 13px center; padding-right: 34px; cursor: pointer;
  }
  .radio-group { display: flex; gap: 10px; }
  .radio-btn { flex: 1; position: relative; }
  .radio-btn input[type="radio"] { position: absolute; opacity: 0; width: 0; height: 0; }
  .radio-btn label { display: flex; align-items: center; justify-content: center; padding: 10px; border: 1.5px solid var(--border); border-radius: 7px; cursor: pointer; font-size: 0.85rem; font-weight: 500; letter-spacing: 0.3px; text-transform: none; color: var(--muted); background: var(--white); transition: all 0.15s; text-align: center; }
  .radio-btn input[type="radio"]:checked + label { border-color: var(--teal); background: var(--teal); color: var(--white); }
  .radio-btn label:hover { border-color: var(--teal); color: var(--teal); }
  .dependent-item { border: 1.5px solid var(--border); border-radius: 8px; padding: 18px; margin-bottom: 14px; position: relative; }
  .dependent-label { font-size: 0.75rem; font-weight: 700; letter-spacing: 1.2px; text-transform: uppercase; color: var(--gold); margin-bottom: 14px; }
  .remove-btn { position: absolute; top: 14px; right: 14px; background: none; border: 1px solid var(--border); color: var(--muted); border-radius: 5px; padding: 3px 9px; font-size: 0.78rem; cursor: pointer; transition: all 0.15s; }
  .remove-btn:hover { border-color: #c0392b; color: #c0392b; }
  .add-btn { display: flex; align-items: center; gap: 7px; margin-top: 4px; background: none; border: 1.5px dashed var(--border); color: var(--teal); border-radius: 8px; padding: 11px 18px; font-size: 0.88rem; font-weight: 600; cursor: pointer; width: 100%; justify-content: center; transition: all 0.15s; font-family: 'Inter', sans-serif; }
  .add-btn:hover { border-color: var(--gold); color: var(--gold); background: #fdf7ee; }
  .section-note { font-size: 0.83rem; color: var(--muted); margin-bottom: 18px; line-height: 1.5; }
  .actions-row { display: flex; gap: 12px; margin: 28px 40px 0; flex-wrap: wrap; }
  .btn-primary { flex: 1; background: var(--teal); color: var(--white); border: none; border-radius: 8px; padding: 15px 24px; font-family: 'Inter', sans-serif; font-size: 0.92rem; font-weight: 600; cursor: pointer; transition: background 0.15s, transform 0.1s; letter-spacing: 0.3px; }
  .btn-primary:hover { background: var(--teal-lt); transform: translateY(-1px); }
  .btn-secondary { background: var(--white); color: var(--teal); border: 1.5px solid var(--border); border-radius: 8px; padding: 15px 20px; font-family: 'Inter', sans-serif; font-size: 0.92rem; font-weight: 600; cursor: pointer; transition: all 0.15s; white-space: nowrap; }
  .btn-secondary:hover { border-color: var(--teal); background: #f0f5f4; }
  .thankyou { display: none; text-align: center; padding: 48px 40px; background: var(--white); border: 1px solid var(--border); border-radius: 10px; margin: 24px 40px 0; }
  .thankyou .check { width: 56px; height: 56px; background: var(--teal); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 18px; font-size: 1.5rem; }
  .thankyou h2 { font-family: 'Playfair Display', serif; font-size: 1.5rem; color: var(--teal); margin-bottom: 10px; }
  .thankyou p { color: var(--muted); font-size: 0.93rem; line-height: 1.7; }
  .footer { text-align: center; padding: 24px 40px 0; color: var(--muted); font-size: 0.8rem; line-height: 1.7; }
  .footer a { color: var(--gold); text-decoration: none; }
  .checkbox-row { display: flex; align-items: center; gap: 12px; cursor: pointer; user-select: none; }
  .checkbox-row input[type="checkbox"] { position: absolute; opacity: 0; width: 0; height: 0; }
  .checkbox-box { width: 20px; height: 20px; border: 1.5px solid var(--border); border-radius: 5px; background: var(--white); flex-shrink: 0; display: flex; align-items: center; justify-content: center; transition: all 0.15s; }
  .checkbox-row input[type="checkbox"]:checked + .checkbox-box { background: var(--teal); border-color: var(--teal); }
  .checkbox-row input[type="checkbox"]:checked + .checkbox-box::after { content: "✓"; color: white; font-size: 0.78rem; font-weight: 700; }
  .checkbox-label { font-size: 0.93rem; font-weight: 500; color: var(--text); }
  .list-item { border: 1.5px solid var(--border); border-radius: 8px; padding: 16px; margin-bottom: 12px; position: relative; }
  .list-item-label { font-size: 0.75rem; font-weight: 700; letter-spacing: 1.2px; text-transform: uppercase; color: var(--gold); margin-bottom: 12px; }
  @media (max-width: 600px) {
    .header { padding: 22px 20px 18px; } .header-name { font-size: 2rem; }
    .intro-band, .section-card, .actions-row, .thankyou, .footer { margin-left: 16px; margin-right: 16px; }
    .section-body { padding: 18px; } .field-grid { grid-template-columns: 1fr; }
    .field-grid .full { grid-column: 1; } .actions-row { flex-direction: column; }
    .btn-primary, .btn-secondary { width: 100%; }
  }
  @media print { body { background: white; } .actions-row, .add-btn, .remove-btn { display: none !important; } }
</style>
</head>
<body>

<header class="header">
  <div class="header-name">Amanda Montgomery</div>
  <div class="header-title">Licensed Health Insurance Broker · Texas</div>
  <div class="header-divider"></div>
</header>

<div class="container">

  <div class="intro-band">
    <p>Thank you for reaching out — I'm glad you're here! To make sure I find you the best coverage options and check for any savings you may qualify for, I'll need a few details about your household. This usually takes <strong>less than 5 minutes</strong> to fill out, and I'll take it from there.</p>
    <p style="margin-top:10px;">Once I receive your information, I'll prepare your personalized quote and reach out with your plan options.</p>
    <div class="privacy-note">
      <span class="lock">🔒</span>
      <span><strong>Privacy reminder:</strong> Please do <em>not</em> include Social Security numbers, immigration documents, or other sensitive ID information here. We'll handle anything like that securely when we speak.</span>
    </div>
    <div class="privacy-note" style="margin-top:10px; border-left-color: var(--teal); background:#eef2f8;">
      <span class="lock">📋</span>
      <span><strong>Action needed — Consent Required:</strong> Before I can compliantly run your quote, I need your signed authorization. You can complete it quickly right here — just fill out your information below and you'll be prompted to review and sign before submitting. If you prefer to skip it here, I'll send a separate consent form to you via <strong>Health Sherpa</strong> by email or text, which must be completed before I can move forward on your quote. Either way works, but completing it here is the fastest path to getting your options!</span>
    </div>
  </div>

  <!-- PRIMARY APPLICANT -->
  <div class="section-card">
    <div class="section-header"><h2>Primary Applicant</h2><span class="section-badge">Required</span></div>
    <div class="section-body">
      <div class="field-grid">
        <div class="field full">
          <label>Full Name <span class="req">*</span></label>
          <input type="text" id="p_name" placeholder="First and last name" autocomplete="name">
        </div>
        <div class="field">
          <label>Date of Birth <span class="req">*</span></label>
          <input type="date" id="p_dob">
        </div>
        <div class="field">
          <label>ZIP Code <span class="req">*</span></label>
          <input type="text" id="p_zip" placeholder="e.g. 77001" maxlength="5">
        </div>
        <div class="field">
          <label>Email Address <span class="req">*</span></label>
          <input type="text" id="p_email" placeholder="e.g. jane@email.com">
        </div>
        <div class="field">
          <label>Phone Number</label>
          <input type="text" id="p_phone" placeholder="e.g. (346) 555-0100">
        </div>
        <div class="field full">
          <label>Preferred Method of Contact <span class="req">*</span></label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_contact" id="p_con_text" value="Text"><label for="p_con_text">Text</label></div>
            <div class="radio-btn"><input type="radio" name="p_contact" id="p_con_email" value="Email"><label for="p_con_email">Email</label></div>
            <div class="radio-btn"><input type="radio" name="p_contact" id="p_con_phone" value="Phone Call"><label for="p_con_phone">Phone Call</label></div>
            <div class="radio-btn"><input type="radio" name="p_contact" id="p_con_any" value="Any"><label for="p_con_any">Any</label></div>
          </div>
        </div>
        <div class="field full">
          <label>Coverage Type Needed <span class="req">*</span></label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_coverage_type" id="p_cov_aca" value="ACA / Marketplace"><label for="p_cov_aca">ACA / Marketplace</label></div>
            <div class="radio-btn"><input type="radio" name="p_coverage_type" id="p_cov_medicare" value="Medicare"><label for="p_cov_medicare">Medicare</label></div>
            <div class="radio-btn"><input type="radio" name="p_coverage_type" id="p_cov_unsure" value="Not Sure"><label for="p_cov_unsure">Not Sure</label></div>
          </div>
        </div>
        <div class="field">
          <label>Sex <span class="req">*</span></label>
          <select id="p_sex"><option value="">Select…</option><option>Male</option><option>Female</option></select>
        </div>
        <div class="field">
          <label>Tobacco User? <span class="req">*</span></label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_tobacco" id="p_tob_y" value="Yes"><label for="p_tob_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="p_tobacco" id="p_tob_n" value="No"><label for="p_tob_n">No</label></div>
          </div>
        </div>
        <div class="field">
          <label>Currently Pregnant?</label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_preg" id="p_preg_y" value="Yes"><label for="p_preg_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="p_preg" id="p_preg_n" value="No"><label for="p_preg_n">No</label></div>
            <div class="radio-btn"><input type="radio" name="p_preg" id="p_preg_na" value="N/A"><label for="p_preg_na">N/A</label></div>
          </div>
        </div>
        <div class="field">
          <label>Parent of a Child Under 19?</label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_parent" id="p_par_y" value="Yes"><label for="p_par_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="p_parent" id="p_par_n" value="No"><label for="p_par_n">No</label></div>
          </div>
        </div>
        <div class="field">
          <label>Eligible for / Enrolled in Other Coverage?</label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="p_other" id="p_oth_y" value="Yes"><label for="p_oth_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="p_other" id="p_oth_n" value="No"><label for="p_oth_n">No</label></div>
          </div>
        </div>
        <div class="field">
          <label>Total Household Members <span class="req">*</span></label>
          <input type="number" id="p_household" min="1" max="20" placeholder="e.g. 3">
        </div>
        <div class="field">
          <label>Estimated Annual Household Income <span class="req">*</span></label>
          <input type="text" id="p_income" placeholder="e.g. $48,000">
        </div>
      </div>
    </div>
  </div>

  <!-- SPOUSE -->
  <div class="section-card">
    <div class="section-header"><h2>Spouse / Partner</h2><span class="section-badge">If Applying</span></div>
    <div class="section-body">
      <p class="section-note">Leave this section blank if your spouse or partner is not applying for coverage with you.</p>
      <div class="field-grid">
        <div class="field full"><label>Full Name</label><input type="text" id="s_name" placeholder="First and last name"></div>
        <div class="field"><label>Date of Birth</label><input type="date" id="s_dob"></div>
        <div class="field"><label>Sex</label><select id="s_sex"><option value="">Select…</option><option>Male</option><option>Female</option></select></div>
        <div class="field">
          <label>Tobacco User?</label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="s_tobacco" id="s_tob_y" value="Yes"><label for="s_tob_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="s_tobacco" id="s_tob_n" value="No"><label for="s_tob_n">No</label></div>
          </div>
        </div>
        <div class="field">
          <label>Eligible for / Enrolled in Other Coverage?</label>
          <div class="radio-group">
            <div class="radio-btn"><input type="radio" name="s_other" id="s_oth_y" value="Yes"><label for="s_oth_y">Yes</label></div>
            <div class="radio-btn"><input type="radio" name="s_other" id="s_oth_n" value="No"><label for="s_oth_n">No</label></div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- DEPENDENTS -->
  <div class="section-card">
    <div class="section-header"><h2>Dependents</h2><span class="section-badge">If Applicable</span></div>
    <div class="section-body">
      <p class="section-note">Add each dependent you'd like to include on the plan — children, other family members, or anyone else in your household applying for coverage.</p>
      <div id="dependents-list"></div>
      <button class="add-btn" onclick="addDependent()"><span style="font-size:1.1rem;">+</span> Add a Dependent</button>
    </div>
  </div>

  <!-- MEDICATIONS -->
  <div class="section-card">
    <div class="section-header"><h2>Current Medications</h2><span class="section-badge">Optional</span></div>
    <div class="section-body">
      <p class="section-note">If you take any regular medications, listing them here helps me find a plan with the best drug coverage for you. Include any out-of-pocket monthly cost if you know it — even an estimate is helpful.</p>
      <div id="medications-list"></div>
      <button class="add-btn" onclick="addMedication()"><span style="font-size:1.1rem;">+</span> Add a Medication</button>
    </div>
  </div>

  <!-- PRIMARY CARE -->
  <div class="section-card">
    <div class="section-header"><h2>Primary Care Provider(s)</h2><span class="section-badge">Optional</span></div>
    <div class="section-body">
      <p class="section-note">If you have a doctor or specialist you'd like to keep, list them below. I'll do my best to find a plan that keeps them in-network.</p>
      <div id="providers-list"></div>
      <button class="add-btn" onclick="addProvider()"><span style="font-size:1.1rem;">+</span> Add a Provider</button>
    </div>
  </div>

  <!-- ADDITIONAL INTERESTS -->
  <div class="section-card">
    <div class="section-header"><h2>Additional Coverage Interests</h2><span class="section-badge">Optional</span></div>
    <div class="section-body">
      <p class="section-note">Let me know if you'd like information on any of the following — I'm happy to help with more than just health coverage.</p>
      <div style="display:flex; flex-direction:column; gap:12px; margin-top:4px;">
        <label class="checkbox-row">
          <input type="checkbox" id="int_life" value="Life Insurance">
          <span class="checkbox-box"></span>
          <span class="checkbox-label">Life Insurance</span>
        </label>
        <label class="checkbox-row">
          <input type="checkbox" id="int_pc" value="Property & Casualty (Home / Auto)">
          <span class="checkbox-box"></span>
          <span class="checkbox-label">Property &amp; Casualty <span style="color:var(--muted); font-weight:400;">(Home / Auto)</span></span>
        </label>
      </div>
    </div>
  </div>

  <!-- ADDITIONAL COMMENTS -->
  <div class="section-card">
    <div class="section-header"><h2>Anything Else I Should Know?</h2><span class="section-badge">Optional</span></div>
    <div class="section-body">
      <p class="section-note">Feel free to share any details that might affect your coverage needs — for example: a recent loss of employer coverage, a life event such as a move or divorce, a new baby, a change in income, or anything else on your mind.</p>
      <div class="field">
        <label>Additional Comments</label>
        <textarea id="comments" rows="4" placeholder="e.g. I recently lost my job-based coverage, I just moved to Texas, I had a baby last month…" style="resize:vertical;"></textarea>
      </div>
    </div>
  </div>

  <!-- ACTIONS -->
  <div class="actions-row" id="action-row">
    <button class="btn-primary" onclick="goToConsent()">Next: Review &amp; Sign Consent →</button>
    <button class="btn-secondary" onclick="window.print()">🖨 Save a Copy</button>
  </div>

  <!-- THANK YOU -->
  <div class="thankyou" id="thankyou">
    <div class="check">✓</div>
    <h2>You're all set!</h2>
    <p>Your information has been sent to Amanda. She'll review your details and reach out with your personalized plan options shortly.<br><br>
    In the meantime, feel free to call or text at <strong>(346) 577-4391</strong> if you have any questions.</p>
    <button class="btn-primary" onclick="downloadPDF()" style="margin-top:20px; max-width:320px;">⬇ Download Your Copy (PDF)</button>
    <p style="font-size:0.8rem; color:var(--muted); margin-top:10px;">Save this for your records — it includes your intake information and signed consent.</p>
  </div>

  <!-- CONSENT PAGE -->
  <div id="consent-page" style="display:none;">
    <div class="section-card" style="margin-top:24px;">
      <div class="section-header"><h2>Agent Consent Authorization</h2><span class="section-badge">Required</span></div>
      <div class="section-body">
        <p style="font-size:0.93rem; color:var(--muted); line-height:1.75; margin-bottom:20px;">
          Please read the following authorization carefully. By signing below, you are granting Amanda Montgomery permission to act as your licensed agent.
        </p>
        <div id="consent-type-badge" style="display:inline-block; background:var(--teal); color:white; font-size:0.75rem; font-weight:600; letter-spacing:1.5px; text-transform:uppercase; padding:4px 12px; border-radius:20px; margin-bottom:16px;"></div>
        <div id="consent-text-box" style="background:#f0f5f4; border-radius:8px; padding:20px 22px; font-size:0.88rem; line-height:1.85; color:var(--text); margin-bottom:24px;"></div>
        <div class="field-grid">
          <div class="field full">
            <label>Electronic Signature <span class="req">*</span></label>
            <p style="font-size:0.8rem; color:var(--muted); margin-bottom:6px;">Type your full name exactly as it appears on your application to sign electronically and confirm your consent.</p>
            <input type="text" id="consent-sig" placeholder="Type your full name here">
          </div>
          <div class="field">
            <label>Date</label>
            <input type="text" id="consent-date" readonly style="background:#f7f7f5; color:var(--muted);">
          </div>
        </div>
        <label class="checkbox-row" style="margin-top:20px;">
          <input type="checkbox" id="consent-agree">
          <span class="checkbox-box"></span>
          <span class="checkbox-label" style="font-size:0.88rem;">I have read and agree to the terms of this consent authorization.</span>
        </label>
      </div>
    </div>
    <div class="actions-row" id="consent-action-row">
      <button class="btn-primary" onclick="submitAll()">✉ Submit Intake &amp; Consent to Amanda</button>
      <button class="btn-secondary" onclick="backToForm()">← Back</button>
    </div>
  </div>

  <div class="footer">
    <p>Amanda Montgomery · Licensed Health Insurance Broker · Texas</p>
    <p><a href="tel:3465774391">(346) 577-4391</a> &nbsp;·&nbsp; <a href="mailto:amandamotgo@gmail.com">amandamotgo@gmail.com</a></p>
    <p style="margin-top:8px; font-size:0.75rem; color:#9eb0ae;">Your information is used solely to prepare your insurance quote and will never be shared or sold.</p>
  </div>

</div>

<script>
let depCount = 0, medCount = 0, provCount = 0;
let submittedData = {};

function val(id) {
  const el = document.getElementById(id);
  return el ? (el.value.trim() || '—') : '—';
}
function getRadio(name) {
  const sel = document.querySelector(`input[name="${name}"]:checked`);
  return sel ? sel.value : 'Not answered';
}

function addDependent() {
  depCount++;
  const id = depCount;
  const div = document.createElement('div');
  div.className = 'dependent-item'; div.id = 'dep-' + id;
  div.innerHTML = `
    <div class="dependent-label">Dependent ${id}</div>
    <button class="remove-btn" onclick="document.getElementById('dep-${id}').remove()">Remove</button>
    <div class="field-grid">
      <div class="field full"><label>Full Name</label><input type="text" id="d${id}_name" placeholder="First and last name"></div>
      <div class="field"><label>Date of Birth</label><input type="date" id="d${id}_dob"></div>
      <div class="field"><label>Sex</label><select id="d${id}_sex"><option value="">Select…</option><option>Male</option><option>Female</option></select></div>
      <div class="field"><label>Relationship to You</label><select id="d${id}_rel"><option value="">Select…</option><option>Child</option><option>Stepchild</option><option>Foster Child</option><option>Other</option></select></div>
      <div class="field"><label>Tobacco User?</label>
        <div class="radio-group">
          <div class="radio-btn"><input type="radio" name="d${id}_tob" id="d${id}_tob_y" value="Yes"><label for="d${id}_tob_y">Yes</label></div>
          <div class="radio-btn"><input type="radio" name="d${id}_tob" id="d${id}_tob_n" value="No"><label for="d${id}_tob_n">No</label></div>
        </div>
      </div>
    </div>`;
  document.getElementById('dependents-list').appendChild(div);
}

function addMedication() {
  medCount++;
  const id = medCount;
  const div = document.createElement('div');
  div.className = 'list-item'; div.id = 'med-' + id;
  div.innerHTML = `
    <div class="list-item-label">Medication ${id}</div>
    <button class="remove-btn" onclick="document.getElementById('med-${id}').remove()">Remove</button>
    <div class="field-grid">
      <div class="field full"><label>Medication Name</label><input type="text" id="med${id}_name" placeholder="e.g. Metformin, Lisinopril"></div>
      <div class="field"><label>Dosage / Frequency</label><input type="text" id="med${id}_dose" placeholder="e.g. 500mg daily"></div>
      <div class="field"><label>Monthly Out-of-Pocket Cost</label><input type="text" id="med${id}_cost" placeholder="e.g. $45 / month or unsure"></div>
    </div>`;
  document.getElementById('medications-list').appendChild(div);
}

function addProvider() {
  provCount++;
  const id = provCount;
  const div = document.createElement('div');
  div.className = 'list-item'; div.id = 'prov-' + id;
  div.innerHTML = `
    <div class="list-item-label">Provider ${id}</div>
    <button class="remove-btn" onclick="document.getElementById('prov-${id}').remove()">Remove</button>
    <div class="field-grid">
      <div class="field full"><label>Provider Name</label><input type="text" id="prov${id}_name" placeholder="e.g. Dr. Maria Lopez"></div>
      <div class="field"><label>Specialty / Practice</label><input type="text" id="prov${id}_spec" placeholder="e.g. Family Medicine, Cardiology"></div>
    </div>`;
  document.getElementById('providers-list').appendChild(div);
}

function goToConsent() {
  const name = val('p_name');
  if (name === '—') { alert("Please enter the primary applicant's name before continuing."); return; }
  const coverageType = getRadio('p_coverage_type');
  const isMedicare = coverageType === 'Medicare';
  const today = new Date();
  const dateStr = today.toLocaleDateString('en-US', { month:'2-digit', day:'2-digit', year:'numeric' });
  document.getElementById('consent-date').value = dateStr;
  const badge = document.getElementById('consent-type-badge');
  badge.textContent = isMedicare ? 'Medicare Consent' : 'ACA / Marketplace Consent';
  badge.style.background = isMedicare ? '#1a5276' : 'var(--teal)';
  const box = document.getElementById('consent-text-box');
  if (isMedicare) {
    box.innerHTML = `<p>I, <strong style="color:var(--teal);">${name}</strong>, authorize <strong>Amanda Montgomery</strong> (Agent/Broker, NPN: 21391594) to act as my authorized representative in connection with my Medicare coverage.</p><br>
      <p>By providing this consent, I authorize my Agent to:</p>
      <ul style="margin:10px 0 10px 20px;">
        <li>Access my Medicare information, including eligibility and enrollment status</li>
        <li>Assist me in comparing and selecting Medicare Advantage, Medicare Supplement (Medigap), and/or Medicare Part D Prescription Drug Plans</li>
        <li>Submit enrollment applications on my behalf</li>
        <li>Communicate with Medicare and plan carriers regarding my coverage</li>
        <li>Provide ongoing service, plan reviews, and enrollment assistance as needed</li>
      </ul>
      <p>I understand that my Agent is not affiliated with the federal Medicare program or the Centers for Medicare &amp; Medicaid Services (CMS). I understand that my Agent will not use or share my personal information for any purpose other than those listed above.</p><br>
      <p>I understand that this consent remains in effect until I revoke it. I may revoke or modify this authorization at any time by contacting my Agent directly.</p><br>
      <p><strong>Agent Name:</strong> Amanda Montgomery<br><strong>Agent NPN:</strong> 21391594<br><strong>Agent Phone:</strong> (346) 577-4391</p>`;
  } else {
    box.innerHTML = `<p>I, <strong style="color:var(--teal);">${name}</strong>, give my permission to <strong>Amanda Montgomery</strong> ("Agent") to serve as the health insurance Agent or broker for myself and my entire household, if applicable, for purposes of enrollment in a Qualified Health Plan offered on the Federally Facilitated Marketplace or State Based Exchange (SBE).</p><br>
      <p>By consenting to this agreement, I authorize the above-mentioned Agent to view and use the confidential information provided by me in writing, electronically, or by phone only for one or more of the following:</p>
      <ul style="margin:10px 0 10px 20px;">
        <li>Searching for an existing Marketplace or SBE application</li>
        <li>Completing an application for eligibility and enrollment in a Marketplace or SBE Qualified Health Plan or other government insurance affordability programs, such as Medicaid and CHIP or advance tax credits to help pay for Marketplace or SBE premiums</li>
        <li>Providing ongoing account maintenance and enrollment assistance, as necessary</li>
        <li>Responding to inquiries from the Marketplace or SBE regarding my application</li>
      </ul>
      <p>I understand that the Agent will not use or share my personally identifiable information (PII) for any purposes other than those listed above. The Agent will ensure that my PII is kept private and safe when collecting, storing, and using my PII for the stated purposes above.</p><br>
      <p>I understand that I do not have to share additional personal information about myself or my health with my Agent beyond what is required on the application for eligibility and enrollment purposes. I understand that my consent remains in effect until I revoke it, and I may revoke or modify my consent at any time by contacting my Agent.</p><br>
      <p><strong>Agent Name:</strong> Amanda Montgomery<br><strong>Agent NPN:</strong> 21391594<br><strong>Agent Phone:</strong> (346) 577-4391</p>`;
  }
  window._coverageType = coverageType;
  document.querySelectorAll('.section-card, .intro-band, #action-row').forEach(el => el.style.display = 'none');
  document.getElementById('consent-page').style.display = 'block';
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function backToForm() {
  document.getElementById('consent-page').style.display = 'none';
  document.querySelectorAll('.section-card, .intro-band').forEach(el => el.style.display = 'block');
  document.getElementById('action-row').style.display = 'flex';
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

async function submitAll() {
  const sig = document.getElementById('consent-sig').value.trim();
  const agreed = document.getElementById('consent-agree').checked;
  if (!sig) { alert('Please type your full name as your electronic signature.'); return; }
  if (!agreed) { alert('Please check the box to confirm you have read and agree to the consent terms.'); return; }

  const data = {
    'Primary - Name': val('p_name'),
    'Primary - Date of Birth': val('p_dob'),
    'Primary - ZIP Code': val('p_zip'),
    'Primary - Email': val('p_email'),
    'Primary - Phone': val('p_phone'),
    'Primary - Preferred Contact': getRadio('p_contact'),
    'Primary - Coverage Type': getRadio('p_coverage_type'),
    'Primary - Sex': val('p_sex'),
    'Primary - Tobacco User': getRadio('p_tobacco'),
    'Primary - Pregnant': getRadio('p_preg'),
    'Primary - Parent Under 19': getRadio('p_parent'),
    'Primary - Other Coverage': getRadio('p_other'),
    'Primary - Household Members': val('p_household'),
    'Primary - Annual Income': val('p_income'),
  };

  const sName = val('s_name');
  if (sName !== '—') {
    data['Spouse - Name'] = sName;
    data['Spouse - Date of Birth'] = val('s_dob');
    data['Spouse - Sex'] = val('s_sex');
    data['Spouse - Tobacco User'] = getRadio('s_tobacco');
    data['Spouse - Other Coverage'] = getRadio('s_other');
  }

  document.querySelectorAll('.dependent-item').forEach((dep, i) => {
    const num = dep.id.replace('dep-', ''); const n = i + 1;
    data[`Dependent ${n} - Name`] = val(`d${num}_name`);
    data[`Dependent ${n} - Date of Birth`] = val(`d${num}_dob`);
    data[`Dependent ${n} - Sex`] = val(`d${num}_sex`);
    data[`Dependent ${n} - Relationship`] = val(`d${num}_rel`);
    data[`Dependent ${n} - Tobacco User`] = getRadio(`d${num}_tob`);
  });

  document.querySelectorAll('[id^="med-"]').forEach((m, i) => {
    const num = m.id.replace('med-', ''); const n = i + 1;
    const mname = document.getElementById(`med${num}_name`)?.value.trim();
    if (mname) {
      data[`Medication ${n} - Name`] = mname;
      data[`Medication ${n} - Dosage`] = document.getElementById(`med${num}_dose`)?.value.trim() || '—';
      data[`Medication ${n} - Monthly Cost`] = document.getElementById(`med${num}_cost`)?.value.trim() || '—';
    }
  });

  document.querySelectorAll('[id^="prov-"]').forEach((p, i) => {
    const num = p.id.replace('prov-', ''); const n = i + 1;
    const pname = document.getElementById(`prov${num}_name`)?.value.trim();
    if (pname) {
      data[`Provider ${n} - Name`] = pname;
      data[`Provider ${n} - Specialty`] = document.getElementById(`prov${num}_spec`)?.value.trim() || '—';
    }
  });

  const interests = [];
  if (document.getElementById('int_life')?.checked) interests.push('Life Insurance');
  if (document.getElementById('int_pc')?.checked) interests.push('Property & Casualty (Home / Auto)');
  if (interests.length) data['Additional Interests'] = interests.join(', ');

  const comments = document.getElementById('comments')?.value.trim();
  if (comments) data['Additional Comments'] = comments;

  data['CONSENT - Electronic Signature'] = sig;
  data['CONSENT - Date'] = document.getElementById('consent-date').value;
  data['CONSENT - Agreed'] = 'Yes — client confirmed consent';
  data['CONSENT - Agent Name'] = 'Amanda Montgomery';
  data['CONSENT - Agent NPN'] = '21391594';

  const btn = document.querySelector('#consent-action-row .btn-primary');
  btn.disabled = true; btn.textContent = 'Sending…';

  try {
    const response = await fetch('https://formspree.io/f/mqerwrqz', {
      method: 'POST',
      headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    });
    if (response.ok) {
      submittedData = data;
      document.getElementById('consent-page').style.display = 'none';
      document.getElementById('thankyou').style.display = 'block';
      document.getElementById('thankyou').scrollIntoView({ behavior: 'smooth', block: 'center' });
    } else {
      btn.disabled = false; btn.textContent = '✉ Submit Intake & Consent to Amanda';
      alert('Something went wrong. Please try again or call Amanda at (346) 577-4391.');
    }
  } catch (err) {
    btn.disabled = false; btn.textContent = '✉ Submit Intake & Consent to Amanda';
    alert('Something went wrong. Please try again or call Amanda at (346) 577-4391.');
  }
}

function generatePDF(data) {
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ unit: 'pt', format: 'letter' });
  const teal = [44, 74, 71], gold = [184, 131, 42], muted = [107, 126, 124], black = [30, 45, 44];
  const pageW = doc.internal.pageSize.getWidth(), margin = 50, colW = pageW - margin * 2;
  let y = 0;

  function checkPage(needed) {
    if (y + needed > doc.internal.pageSize.getHeight() - 50) { doc.addPage(); y = 50; }
  }
  function sectionHeader(title) {
    checkPage(40);
    doc.setFillColor(...teal); doc.rect(margin, y, colW, 22, 'F');
    doc.setTextColor(255,255,255); doc.setFontSize(10); doc.setFont('helvetica','bold');
    doc.text(title, margin + 10, y + 15); y += 30;
  }
  function fieldRow(label, value) {
    checkPage(20);
    doc.setFontSize(8.5); doc.setFont('helvetica','bold'); doc.setTextColor(...muted);
    doc.text(label + ':', margin, y);
    doc.setFont('helvetica','normal'); doc.setTextColor(...black);
    const lines = doc.splitTextToSize(value || '—', colW - 140);
    doc.text(lines, margin + 140, y); y += Math.max(lines.length * 13, 16);
  }
  function divider() {
    checkPage(10); doc.setDrawColor(220,228,227); doc.setLineWidth(0.5);
    doc.line(margin, y, pageW - margin, y); y += 10;
  }

  // Header
  doc.setFillColor(...teal); doc.rect(0, 0, pageW, 72, 'F');
  doc.setTextColor(255,255,255); doc.setFontSize(22); doc.setFont('helvetica','italic');
  doc.text('Amanda Montgomery', pageW/2, 32, { align:'center' });
  doc.setFontSize(8); doc.setFont('helvetica','normal'); doc.setTextColor(212,160,78);
  doc.text('LICENSED HEALTH INSURANCE BROKER · TEXAS', pageW/2, 48, { align:'center' });
  doc.setDrawColor(...gold); doc.setLineWidth(1); doc.line(pageW/2-25, 56, pageW/2+25, 56);
  doc.setFontSize(9); doc.setTextColor(255,255,255);
  doc.text('Client Intake & Consent Form', pageW/2, 66, { align:'center' });
  y = 92;

  doc.setFontSize(8); doc.setTextColor(...muted); doc.setFont('helvetica','normal');
  doc.text(`Submitted: ${data['CONSENT - Date'] || new Date().toLocaleDateString('en-US')}`, pageW - margin, y, { align:'right' });
  y += 20;

  // Primary
  sectionHeader('PRIMARY APPLICANT');
  ['Name','Date of Birth','ZIP Code','Email','Phone','Preferred Contact','Coverage Type','Sex',
   'Tobacco User','Pregnant','Parent Under 19','Other Coverage','Household Members','Annual Income']
    .forEach(k => { if (data[`Primary - ${k}`]) fieldRow(k, data[`Primary - ${k}`]); });
  y += 8;

  // Spouse
  if (data['Spouse - Name']) {
    sectionHeader('SPOUSE / PARTNER');
    ['Name','Date of Birth','Sex','Tobacco User','Other Coverage']
      .forEach(k => { if (data[`Spouse - ${k}`]) fieldRow(k, data[`Spouse - ${k}`]); });
    y += 8;
  }

  // Dependents
  let di = 1;
  while (data[`Dependent ${di} - Name`]) {
    sectionHeader(`DEPENDENT ${di}`);
    ['Name','Date of Birth','Sex','Relationship','Tobacco User']
      .forEach(k => { if (data[`Dependent ${di} - ${k}`]) fieldRow(k, data[`Dependent ${di} - ${k}`]); });
    y += 8; di++;
  }

  // Medications
  let mi = 1, hasMeds = false;
  while (data[`Medication ${mi} - Name`]) {
    if (!hasMeds) { sectionHeader('CURRENT MEDICATIONS'); hasMeds = true; }
    fieldRow(`Medication ${mi}`, `${data[`Medication ${mi} - Name`]} | ${data[`Medication ${mi} - Dosage`]||'—'} | Cost: ${data[`Medication ${mi} - Monthly Cost`]||'—'}`);
    divider(); mi++;
  }
  if (hasMeds) y += 4;

  // Providers
  let pi = 1, hasProvs = false;
  while (data[`Provider ${pi} - Name`]) {
    if (!hasProvs) { sectionHeader('PRIMARY CARE PROVIDERS'); hasProvs = true; }
    fieldRow(`Provider ${pi}`, `${data[`Provider ${pi} - Name`]} — ${data[`Provider ${pi} - Specialty`]||'—'}`);
    pi++;
  }
  if (hasProvs) y += 8;

  // Additional info
  if (data['Additional Interests'] || data['Additional Comments']) {
    sectionHeader('ADDITIONAL INFORMATION');
    if (data['Additional Interests']) fieldRow('Coverage Interests', data['Additional Interests']);
    if (data['Additional Comments']) fieldRow('Comments', data['Additional Comments']);
    y += 8;
  }

  // Consent
  const isMedicare = data['Primary - Coverage Type'] === 'Medicare';
  const consentLabel = isMedicare ? 'MEDICARE AGENT CONSENT AUTHORIZATION' : 'ACA / MARKETPLACE AGENT CONSENT AUTHORIZATION';
  checkPage(160);
  sectionHeader(consentLabel);

  const consentText = isMedicare
    ? `I, ${data['CONSENT - Electronic Signature'] || data['Primary - Name'] || ''}, authorize Amanda Montgomery (Agent/Broker, NPN: 21391594) to act as my authorized representative in connection with my Medicare coverage. I authorize my Agent to: access my Medicare information including eligibility and enrollment status; assist me in comparing and selecting Medicare Advantage, Medicare Supplement (Medigap), and/or Medicare Part D Prescription Drug Plans; submit enrollment applications on my behalf; communicate with Medicare and plan carriers regarding my coverage; and provide ongoing service and enrollment assistance as needed. I understand that my Agent is not affiliated with the federal Medicare program or CMS. I understand that my consent remains in effect until I revoke it, and I may revoke or modify this authorization at any time by contacting my Agent.`
    : `I, ${data['CONSENT - Electronic Signature'] || data['Primary - Name'] || ''}, give my permission to Amanda Montgomery ("Agent") to serve as the health insurance Agent or broker for myself and my entire household, if applicable, for purposes of enrollment in a Qualified Health Plan offered on the Federally Facilitated Marketplace or State Based Exchange (SBE). By consenting to this agreement, I authorize the above-mentioned Agent to view and use the confidential information provided by me in writing, electronically, or by phone only for the following purposes: searching for an existing Marketplace or SBE application; completing an application for eligibility and enrollment in a Marketplace or SBE Qualified Health Plan or other government insurance affordability programs such as Medicaid, CHIP, or advance tax credits; providing ongoing account maintenance and enrollment assistance; and responding to inquiries from the Marketplace or SBE regarding my application. I understand that the Agent will not use or share my personally identifiable information (PII) for any purposes other than those listed above. I understand that my consent remains in effect until I revoke it, and I may revoke or modify my consent at any time by contacting my Agent.`;

  doc.setFontSize(8); doc.setTextColor(...muted); doc.setFont('helvetica','normal');
  const cLines = doc.splitTextToSize(consentText, colW);
  doc.text(cLines, margin, y); y += cLines.length * 12 + 14;

  fieldRow('Agent Name', 'Amanda Montgomery');
  fieldRow('Agent NPN', '21391594');
  fieldRow('Agent Phone', '(346) 577-4391');
  y += 6; divider();
  fieldRow('Electronic Signature', data['CONSENT - Electronic Signature'] || '—');
  fieldRow('Date Signed', data['CONSENT - Date'] || '—');
  fieldRow('Consent Agreed', data['CONSENT - Agreed'] || '—');

  // Footer
  const fY = doc.internal.pageSize.getHeight() - 28;
  doc.setDrawColor(...teal); doc.setLineWidth(0.5); doc.line(margin, fY-6, pageW-margin, fY-6);
  doc.setFontSize(7.5); doc.setTextColor(...muted);
  doc.text('A. Montgomery Insurance · amandamotgo@gmail.com · (346) 577-4391 · amontgomery-insurance.square.site', pageW/2, fY, { align:'center' });

  return doc;
}

function downloadPDF() {
  const doc = generatePDF(submittedData);
  const clientName = (submittedData['Primary - Name'] || 'Client').replace(/\s+/g, '_');
  doc.save(`${clientName}_Intake_Consent.pdf`);
}
</script>
</body>
</html>
