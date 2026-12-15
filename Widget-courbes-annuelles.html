# gitgi442.github.io

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Courbe annuelle</title>
<script src="https://docs.getgrist.com/grist-plugin-api.js"></script>
<script src="https://cdn.plot.ly/plotly-2.35.2.min.js"></script>
<style>
  html, body { margin: 0; height: 100%; font-family: sans-serif; }
  #chart { width: 100%; height: 100%; }
  #msg { padding: 16px; color: #666; }
</style>
</head>
<body>
<div id="msg">Associez les colonnes « Année » et « Valeur » dans le panneau de droite.</div>
<div id="chart"></div>

<script>
// 1. Déclaration des colonnes à mapper dans le panneau Grist
grist.ready({
  requiredAccess: 'read table',
  columns: [
    { name: 'annee',  title: 'Année',  type: 'Date,Int,Numeric,Text' },
    { name: 'valeur', title: 'Valeur', type: 'Numeric,Int' }
  ]
});

// 2. Convertit une valeur Grist (date en secondes epoch, entier ou texte) en année
function toYear(v) {
  if (v === null || v === undefined || v === '') return null;
  const n = typeof v === 'number' ? v : parseInt(v, 10);
  if (Number.isNaN(n)) return null;
  // Les dates Grist arrivent en secondes depuis 1970 ; sinon on suppose que c'est déjà une année
  return Math.abs(n) > 10000 ? new Date(n * 1000).getUTCFullYear() : n;
}

// 3. Dessin du graphique à chaque changement des données
grist.onRecords(function (records, mappings) {
  const rows = grist.mapColumnNames(records);
  if (!rows) {
    document.getElementById('msg').style.display = 'block';
    document.getElementById('chart').style.display = 'none';
    return;
  }
  document.getElementById('msg').style.display = 'none';
  document.getElementById('chart').style.display = 'block';

  // Somme des valeurs par année
  const totals = new Map();
  for (const r of rows) {
    const y = toYear(r.annee);
    const val = Number(r.valeur);
    if (y === null || Number.isNaN(val)) continue;
    totals.set(y, (totals.get(y) || 0) + val);
  }
  const years = [...totals.keys()].sort((a, b) => a - b);
  const values = years.map(y => totals.get(y));

  const trace = {
    x: years,
    y: values,
    type: 'scatter',
    mode: 'lines+markers',
    line: { color: '#1f77b4', width: 2 },
    hovertemplate: '%{x} : %{y:,.0f} €<extra></extra>'
  };

  const layout = {
    margin: { l: 80, r: 20, t: 20, b: 50 },
    xaxis: {
      title: 'année',
      type: 'linear',
      tickmode: 'linear',   // graduations régulières...
      dtick: 1,             // ...une par an, pas de valeurs intermédiaires
      tickformat: 'd'       // entier, sans séparateur ni décimale
    },
    yaxis: {
      title: 'budget (€)',
      tickformat: ',.0f',
      rangemode: 'tozero'
    }
  };

  Plotly.react('chart', [trace], layout, { responsive: true, displaylogo: false });
});
</script>
</body>
</html>
