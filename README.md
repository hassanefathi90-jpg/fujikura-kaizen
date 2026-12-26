[Nouveau document texte.HTML](https://github.com/user-attachments/files/36877866/Nouveau.document.texte.HTML)
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kaizen Idea — Fujikura Automotive</title>
<style>
  :root{--navy:#17436b;--navy-dark:#173e63;--green:#16834a;--text:#17212b;--muted:#5b6875;--bg:#f3f5f7;--border:#dce2e8}
  *{box-sizing:border-box}
  body{margin:0;padding:18px;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--text)}
  main{max-width:640px;margin:0 auto;background:#fff;border:1px solid var(--border);border-radius:16px;padding:24px}
  header{border-bottom:3px solid var(--navy);padding-bottom:14px;margin-bottom:18px}
  .brand{font-size:12px;font-weight:bold;letter-spacing:.08em;color:#526477}
  h1{font-size:24px;margin:8px 0 4px;color:var(--navy-dark)}
  header p{margin:0;color:var(--muted);font-size:14px}
  label{display:block;font-size:14px;font-weight:700;margin:14px 0 6px}
  input,select,textarea{width:100%;font:inherit;font-size:16px;padding:12px;border:1px solid #bdc8d2;border-radius:9px;background:#fff}
  textarea{resize:vertical;min-height:84px}
  #sendBtn{width:100%;margin-top:20px;padding:16px;border:0;border-radius:10px;background:var(--green);color:#fff;font-size:17px;font-weight:bold;cursor:pointer}
  #status{margin-top:10px;font-size:13px;color:#345;min-height:18px}
</style>
</head>
<body>
<main>
  <header>
    <div class="brand">FUJIKURA AUTOMOTIVE · MOROCCO-TANGIER</div>
    <h1>💡 KAIZEN IDEA</h1>
    <p>Remplissez le formulaire puis appuyez sur Envoyer pour ouvrir WhatsApp.</p>
  </header>

  <form id="ideaForm">
    <label for="employeeId">Employee ID / Matricule *</label>
    <input id="employeeId" name="employeeId" required autocomplete="off" placeholder="Ex. 12345">

    <label for="employeeName">Name &amp; surname / Nom et prénom *</label>
    <input id="employeeName" name="employeeName" required autocomplete="name" placeholder="Nom et prénom">

    <label for="process">Process / Zone *</label>
    <select id="process" name="process" required>
      <option value="">Choisir une zone</option>
      <option>Cutting</option><option>Preparation</option><option>APM</option><option>APT</option>
      <option>SE27</option><option>Skoda Inter</option><option>Skoda Engine</option><option>Other</option>
    </select>

    <label for="team">Team / Shift / Équipe</label>
    <input id="team" name="team" placeholder="Équipe / Shift">

    <label for="category">Idea category / Catégorie *</label>
    <select id="category" name="category" required>
      <option value="">Choisir une catégorie</option>
      <option>Safety / Sécurité</option><option>Quality / Qualité</option>
      <option>Productivity / Productivité</option><option>5S</option>
      <option>Ergonomics / Ergonomie</option><option>Cost reduction / Réduction des coûts</option><option>Other / Autre</option>
    </select>

    <label for="problem">Problem observed / Problème constaté *</label>
    <textarea id="problem" name="problem" required placeholder="Décrivez le problème..."></textarea>

    <label for="improvement">Proposed improvement / Amélioration proposée *</label>
    <textarea id="improvement" name="improvement" required placeholder="Décrivez votre idée..."></textarea>

    <label for="benefit">Expected benefit / Gain attendu</label>
    <textarea id="benefit" name="benefit" placeholder="Gain attendu (optionnel)"></textarea>

    <button id="sendBtn" type="submit">ENVOYER VERS WHATSAPP (+212786790168)</button>
    <p id="status" aria-live="polite"></p>
  </form>
</main>

<script>
const PHONE = '212786790168';
document.getElementById('ideaForm').addEventListener('submit', function(e) {
  e.preventDefault();
  if (!this.reportValidity()) return;
  const d = new FormData(this);
  const msg = [
    '💡 NOUVELLE IDÉE KAIZEN',
    'Matricule : ' + d.get('employeeId').trim(),
    'Nom et prénom : ' + d.get('employeeName').trim(),
    'Process / Zone : ' + d.get('process'),
    'Équipe / Shift : ' + (d.get('team').trim() || 'Non renseigné'),
    'Catégorie : ' + d.get('category'),
    'Problème : ' + d.get('problem').trim(),
    'Amélioration : ' + d.get('improvement').trim(),
    'Gain attendu : ' + (d.get('benefit').trim() || 'Non renseigné')
  ].join('\n');

  document.getElementById('status').textContent = 'Ouverture de WhatsApp…';
  window.location.href = 'https://wa.me/' + PHONE + '?text=' + encodeURIComponent(msg);
});
</script>
</body>
</html>
