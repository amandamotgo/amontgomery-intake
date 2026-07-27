<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>New Client Intake — Amanda Montgomery Insurance</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --teal:    #2C4A47;
    --teal-lt: #3a5e5a;
    --gold:    #B8832A;
    --gold-lt: #d4a04e;
    --cream:   #FAFAF8;
    --white:   #ffffff;
    --text:    #1e2d2c;
    --muted:   #6b7e7c;
    --border:  #dde4e3;
    --focus:   #B8832A;
  }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--cream);
    color: var(--text);
    font-size: 15px;
    line-height: 1.6;
  }

  /* ── HEADER ── */
  .header {
    background: var(--teal);
    padding: 28px 40px 24px;
    text-align: center;
  }
  .header-name {
    font-family: 'Playfair Display', serif;
    font-style: italic;
    font-weight: 400;
    font-size: 2.6rem;
    color: var(--white);
    letter-spacing: 0.5px;
    line-height: 1.1;
  }
  .header-title {
    font-family: 'Inter', sans-serif;
    font-size: 0.72rem;
    font-weight: 500;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--gold-lt);
    margin-top: 6px;
  }
  .header-divider {
    width: 40px;
    height: 1.5px;
    background: var(--gold);
    margin: 14px auto 0;
  }

  /* ── INTRO BAND ── */
  .intro-band {
    background: var(--white);
    border-bottom: 1px solid var(--border);
    padding: 28px 40px;
    max-width: 760px;
    margin: 0 auto;
  }
  .intro-band p {
    color: var(--muted);
    font-size: 0.93rem;
    line-height: 1.75;
  }
  .intro-band strong { color: var(--teal); font-weight: 600; }

  .privacy-note {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    background: #f0f5f4;
    border-left: 3px solid var(--gold);
    padding: 12px 16px;
    border-radius: 0 6px 6px 0;
    margin-top: 16px;
    font-size: 0.87rem;
    color: var(--teal);
  }
  .privacy-note .lock { font-size: 1rem; flex-shrink: 0; margin-top: 1px; }

  /* ── MAIN CONTAINER ── */
  .container {
    max-width: 760px;
    margin: 0 auto;
    padding: 0 0 60px;
  }

  /* ── SECTION CARD ── */
  .section-card {
    background: var(--white);
    border: 1px solid var(--border);
    border-radius: 10px;
    margin: 24px 40px 0;
    overflow: hidden;
  }
  .section-header {
    background: var(--teal);
    padding: 14px 24px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .section-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: 1.05rem;
    font-weight: 600;
    color: var(--white);
    letter-spacing: 0.2px;
  }
  .section-badge {
    font-size: 0.68rem;
    font-weight: 600;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--gold-lt);
    background: rgba(255,255,255,0.1);
    padding: 2px 8px;
    border-radius: 20px;
    margin-left: auto;
  }

  .section-body {
    padding: 24px;
  }

  /* ── FIELD GRID ── */
  .field-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px 20px;
  }
  .field-grid .full { grid-column: 1 / -1; }

  .field {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }
  label {
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 0.8px;
    text-transform: uppercase;
    color: var(--muted);
  }
  label .req { color: var(--gold); margin-left: 2px; }

  input[type="text"],
  input[type="date"],
  input[type="number"],
  select,
  textarea {
    width: 100%;
    padding: 10px 13px;
    border: 1.5px solid var(--border);
    border-radius: 7px;
    font-family: 'Inter', sans-serif;
    font-size: 0.92rem;
    color: var(--text);
    background: var(--white);
    transition: border-color 0.15s, box-shadow 0.15s;
    appearance: none;
    -webkit-appearance: none;
  }
  input:focus, select:focus, textarea:focus {
    outline: none;
    border-color: var(--gold);
    box-shadow: 0 0 0 3px rgba(184,131,42,0.12);
  }
  input::placeholder, textarea::placeholder { color: #b0bcbb; }

  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%236b7e7c' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 13px center;
    padding-right: 34px;
    cursor: pointer;
  }

  /* ── RADIO / YES-NO ── */
  .radio-group {
    display: flex;
    gap: 10px;
  }
  .radio-btn {
    flex: 1;
    position: relative;
  }
  .radio-btn input[type="radio"] {
    position: absolute;
    opacity: 0;
    width: 0;
    height: 0;
  }
  .radio-btn label {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 10px;
    border: 1.5px solid var(--border);
    border-radius: 7px;
    cursor: pointer;
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 0.3px;
    text-transform: none;
    color: var(--muted);
    background: var(--white);
    transition: all 0.15s;
    text-align: center;
  }
  .radio-btn input[type="radio"]:checked + label {
    border-color: var(--teal);
    background: var(--teal);
    color: var(--white);
  }
  .radio-btn label:hover { border-color: var(--teal); color: var(--teal); }

  /* ── DEPENDENT CARD ── */
  .dependent-item {
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 18px;
    margin-bottom: 14px;
    position: relative;
  }
  .dependent-label {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 1.2px;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 14px;
  }
  .remove-btn {
    position: absolute;
    top: 14px;
    right: 14px;
    background: none;
    border: 1px solid var(--border);
    color: var(--muted);
    border-radius: 5px;
    padding: 3px 9px;
    font-size: 0.78rem;
    cursor: pointer;
    transition: all 0.15s;
  }
  .remove-btn:hover { border-color: #c0392b; color: #c0392b; }

  .add-btn {
    display: flex;
    align-items: center;
    gap: 7px;
    margin-top: 4px;
    background: none;
    border: 1.5px dashed var(--border);
    color: var(--teal);
    border-radius: 8px;
    padding: 11px 18px;
    font-size: 0.88rem;
    font-weight: 600;
    cursor: pointer;
    width: 100%;
    justify-content: center;
    transition: all 0.15s;
    font-family: 'Inter', sans-serif;
  }
  .add-btn:hover { border-color: var(--gold); color: var(--gold); background: #fdf7ee; }

  /* ── SECTION DIVIDER ── */
  .section-note {
    font-size: 0.83rem;
    color: var(--muted);
    margin-bottom: 18px;
    line-height: 1.5;
  }

  /* ── ACTIONS ── */
  .actions-row {
    display: flex;
    gap: 12px;
    margin: 28px 40px 0;
    flex-wrap: wrap;
  }
  .btn-primary {
    flex: 1;
    background: var(--teal);
    color: var(--white);
    border: none;
    border-radius: 8px;
    padding: 15px 24px;
    font-family: 'Inter', sans-serif;
    font-size: 0.92rem;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.15s, transform 0.1s;
    letter-spacing: 0.3px;
  }
  .btn-primary:hover { background: var(--teal-lt); transform: translateY(-1px); }

  .btn-secondary {
    background: var(--white);
    color: var(--teal);
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 15px 20px;
    font-family: 'Inter', sans-serif;
    font-size: 0.92rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.15s;
    white-space: nowrap;
  }
  .btn-secondary:hover { border-color: var(--teal); background: #f0f5f4; }

  /* ── THANK YOU ── */
  .thankyou {
    display: none;
    text-align: center;
    padding: 48px 40px;
    background: var(--white);
    border: 1px solid var(--border);
    border-radius: 10px;
    margin: 24px 40px 0;
  }
  .thankyou .check {
    width: 56px;
    height: 56px;
    background: var(--teal);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 18px;
    font-size: 1.5rem;
  }
  .thankyou h2 {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    color: var(--teal);
    margin-bottom: 10px;
  }
  .thankyou p { color: var(--muted); font-size: 0.93rem; line-height: 1.7; }

  /* ── FOOTER ── */
  .footer {
    text-align: center;
    padding: 24px 40px 0;
    color: var(--muted);
    font-size: 0.8rem;
    line-height: 1.7;
  }
  .footer a { color: var(--gold); text-decoration: none; }

  /* ── RESPONSIVE ── */
  @media (max-width: 600px) {
    .header { padding: 22px 20px 18px; }
    .header-name { font-size: 2rem; }
    .intro-band, .section-card, .actions-row, .thankyou, .footer { margin-left: 16px; margin-right: 16px; }
    .section-body { padding: 18px; }
    .field-grid { grid-template-columns: 1fr; }
    .field-grid .full { grid-column: 1; }
    .actions-row { flex-direction: column; }
    .btn-primary, .btn-secondary { width: 100%; }
  }

  @media print {
    body { background: white; }
    .actions-row, .add-btn, .remove-btn { display: none !important; }
  }
</style>
</head>
<body>

<!-- HEADER -->
<header class="header">
  <div class="header-name">Amanda Montgomery</div>
  <div class="header-title">Licensed Health Insurance Broker · Texas</div>
  <div class="header-divider"></div>
</header>

<div class="container">

  <!-- INTRO -->
  <div class="intro-band">
    <p>
      Thank you for reaching out — I'm glad you're here! To make sure I find you the best coverage options and check for any savings you may qualify for, I'll need a few details about your household. This usually takes <strong>less than 5 minutes</strong> to fill out, and I'll take it from there.
    </p>
    <p style="margin-top:10px;">Once I receive your information, I'll prepare your personalized quote and reach out with your plan options.</p>
    <div class="privacy-note">
      <span class="lock">🔒</span>
      <span><strong>Privacy reminder:</strong> Please do <em>not</em> include Social Security numbers, immigration documents, or other sensitive ID information here. We'll handle anything like that securely when we speak.</span>
    </div>
  </div>

  <!-- PRIMARY APPLICANT -->
  <div class="section-card">
    <div class="section-header">
      <h2>Primary Applicant</h2>
      <span class="section-badge">Required</span>
    </div>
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
          <label>Sex <span class="req">*</span></label>
          <select id="p_sex">
            <option value="">Select…</option>
            <option>Male</option>
            <option>Female</option>
          </select>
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
          <label>Estimated 2026 Household Income <span class="req">*</span></label>
          <input type="text" id="p_income" placeholder="e.g. $48,000">
        </div>

      </div>
    </div>
  </div>

  <!-- SPOUSE -->
  <div class="section-card">
    <div class="section-header">
      <h2>Spouse / Partner</h2>
      <span class="section-badge">If Applying</span>
    </div>
    <div class="section-body">
      <p class="section-note">Leave this section blank if your spouse or partner is not applying for coverage with you.</p>
      <div class="field-grid">

        <div class="field full">
          <label>Full Name</label>
          <input type="text" id="s_name" placeholder="First and last name">
        </div>

        <div class="field">
          <label>Date of Birth</label>
          <input type="date" id="s_dob">
        </div>

        <div class="field">
          <label>Sex</label>
          <select id="s_sex">
            <option value="">Select…</option>
            <option>Male</option>
            <option>Female</option>
          </select>
        </div>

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
    <div class="section-header">
      <h2>Dependents</h2>
      <span class="section-badge">If Applicable</span>
    </div>
    <div class="section-body">
      <p class="section-note">Add each dependent you'd like to include on the plan — children, other family members, or anyone else in your household applying for coverage.</p>
      <div id="dependents-list"></div>
      <button class="add-btn" onclick="addDependent()">
        <span style="font-size:1.1rem;">+</span> Add a Dependent
      </button>
    </div>
  </div>

  <!-- ACTIONS -->
  <div class="actions-row" id="action-row">
    <button class="btn-primary" onclick="submitForm()">✉ Send My Information to Amanda</button>
    <button class="btn-secondary" onclick="window.print()">🖨 Save a Copy</button>
  </div>

  <!-- THANK YOU -->
  <div class="thankyou" id="thankyou">
    <div class="check">✓</div>
    <h2>You're all set!</h2>
    <p>Your information has been sent to Amanda. She'll review your details and reach out with your personalized plan options shortly.<br><br>
    In the meantime, feel free to call or text at <strong>(346) 577-4391</strong> if you have any questions.</p>
  </div>

  <!-- FOOTER -->
  <div class="footer">
    <p>Amanda Montgomery · Licensed Health Insurance Broker · Texas</p>
    <p><a href="tel:3465774391">(346) 577-4391</a> &nbsp;·&nbsp; <a href="mailto:amandamotgo@gmail.com">amandamotgo@gmail.com</a></p>
    <p style="margin-top:8px; font-size:0.75rem; color:#9eb0ae;">Your information is used solely to prepare your insurance quote and will never be shared or sold.</p>
  </div>

</div><!-- /container -->

<script>
let depCount = 0;

function addDependent() {
  depCount++;
  const id = depCount;
  const list = document.getElementById('dependents-list');
  const div = document.createElement('div');
  div.className = 'dependent-item';
  div.id = 'dep-' + id;
  div.innerHTML = `
    <div class="dependent-label">Dependent ${id}</div>
    <button class="remove-btn" onclick="removeDependent(${id})">Remove</button>
    <div class="field-grid">
      <div class="field full">
        <label>Full Name</label>
        <input type="text" id="d${id}_name" placeholder="First and last name">
      </div>
      <div class="field">
        <label>Date of Birth</label>
        <input type="date" id="d${id}_dob">
      </div>
      <div class="field">
        <label>Sex</label>
        <select id="d${id}_sex">
          <option value="">Select…</option>
          <option>Male</option>
          <option>Female</option>
        </select>
      </div>
      <div class="field">
        <label>Relationship to You</label>
        <select id="d${id}_rel">
          <option value="">Select…</option>
          <option>Child</option>
          <option>Stepchild</option>
          <option>Foster Child</option>
          <option>Other</option>
        </select>
      </div>
      <div class="field">
        <label>Tobacco User?</label>
        <div class="radio-group">
          <div class="radio-btn"><input type="radio" name="d${id}_tob" id="d${id}_tob_y" value="Yes"><label for="d${id}_tob_y">Yes</label></div>
          <div class="radio-btn"><input type="radio" name="d${id}_tob" id="d${id}_tob_n" value="No"><label for="d${id}_tob_n">No</label></div>
        </div>
      </div>
    </div>
  `;
  list.appendChild(div);
}

function removeDependent(id) {
  const el = document.getElementById('dep-' + id);
  if (el) el.remove();
}

function getRadio(name) {
  const sel = document.querySelector(`input[name="${name}"]:checked`);
  return sel ? sel.value : 'Not answered';
}

function val(id) {
  const el = document.getElementById(id);
  return el ? (el.value.trim() || '—') : '—';
}

async function submitForm() {
  const name = val('p_name');
  if (name === '—') {
    alert('Please enter the primary applicant\'s name before submitting.');
    return;
  }

  // Build data object for Formspree
  const data = {
    // Primary Applicant
    'Primary - Name':             val('p_name'),
    'Primary - Date of Birth':    val('p_dob'),
    'Primary - ZIP Code':         val('p_zip'),
    'Primary - Sex':              val('p_sex'),
    'Primary - Tobacco User':     getRadio('p_tobacco'),
    'Primary - Pregnant':         getRadio('p_preg'),
    'Primary - Parent Under 19':  getRadio('p_parent'),
    'Primary - Other Coverage':   getRadio('p_other'),
    'Primary - Household Members': val('p_household'),
    'Primary - 2026 Income':      val('p_income'),
  };

  // Spouse
  const sName = val('s_name');
  if (sName !== '—') {
    data['Spouse - Name']           = sName;
    data['Spouse - Date of Birth']  = val('s_dob');
    data['Spouse - Sex']            = val('s_sex');
    data['Spouse - Tobacco User']   = getRadio('s_tobacco');
    data['Spouse - Other Coverage'] = getRadio('s_other');
  }

  // Dependents
  const deps = document.querySelectorAll('.dependent-item');
  deps.forEach((dep, i) => {
    const num = dep.id.replace('dep-', '');
    const n = i + 1;
    data[`Dependent ${n} - Name`]         = val(`d${num}_name`);
    data[`Dependent ${n} - Date of Birth`] = val(`d${num}_dob`);
    data[`Dependent ${n} - Sex`]           = val(`d${num}_sex`);
    data[`Dependent ${n} - Relationship`]  = val(`d${num}_rel`);
    data[`Dependent ${n} - Tobacco User`]  = getRadio(`d${num}_tob`);
  });

  // Disable button while sending
  const btn = document.querySelector('.btn-primary');
  btn.disabled = true;
  btn.textContent = 'Sending…';

  try {
    const response = await fetch('https://formspree.io/f/mqerwrqz', {
      method: 'POST',
      headers: { 'Accept': 'application/json', 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    });

    if (response.ok) {
      document.getElementById('action-row').style.display = 'none';
      document.getElementById('thankyou').style.display = 'block';
      document.getElementById('thankyou').scrollIntoView({ behavior: 'smooth', block: 'center' });
    } else {
      btn.disabled = false;
      btn.textContent = '✉ Send My Information to Amanda';
      alert('Something went wrong. Please try again or call Amanda at (346) 577-4391.');
    }
  } catch (err) {
    btn.disabled = false;
    btn.textContent = '✉ Send My Information to Amanda';
    alert('Something went wrong. Please try again or call Amanda at (346) 577-4391.');
  }
}
</script>
</body>
</html>
