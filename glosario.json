// generar-glosario.js — v2.0 (URLs corregidas para la nueva estructura de rla-es)
const https = require('https');
const fs = require('fs');

// ═══ Utilidades de descarga ═══
const get = (url) => new Promise((resolve, reject) => {
  https.get(url, { headers: { 'User-Agent': 'glosario-script/2.0' } }, res => {
    let data = '';
    res.on('data', c => data += c);
    res.on('end', () => resolve(data));
  }).on('error', reject);
});

async function pool(items, n, fn) {
  const out = new Array(items.length);
  let i = 0;
  await Promise.all(Array(Math.min(n, items.length)).fill(0).map(async () => {
    while (i < items.length) {
      const idx = i++;
      try { out[idx] = await fn(items[idx]); } catch { out[idx] = ''; }
    }
  }));
  return out;
}

const parseWords = (raw) => {
  if (!raw || raw.startsWith('404')) return [];
  return raw.split('\n')
    .filter(l => l && !l.startsWith('#'))
    .map(l => l.split('/')[0].trim().toLowerCase())
    .filter(w => w.length > 1 && /^[a-záéíóúüñ]+$/.test(w));
};

(async () => {
  const BASE = 'https://raw.githubusercontent.com/sbosio/rla-es/master/ortografia/palabras/RAE';
  const FILES = [
    'Adjetivos.txt','Adverbios.txt','ConjugacionesIrregulares.txt','Interjecciones.txt',
    'NombresCompuestos.txt','NombresComunes.txt','NombresFemeninos.txt','NombresMasculinos.txt',
    'NombresMasculinosFemeninos.txt','ParticipiosIrregulares.txt','VerbosIntransitivos.txt',
    'VerbosIntransitivosPronominales.txt','VerbosPronominales.txt','VerbosTransitivos.txt',
    'VerbosTransitivosIntransitivos.txt','VerbosTransitivosIntransitivosPronominales.txt',
    'VerbosTransitivosPronominales.txt'
  ];
  const LATAM = ['es_AR','es_BO','es_CL','es_CO','es_CR','es_CU','es_DO','es_EC','es_GT',
                 'es_HN','es_MX','es_NI','es_PA','es_PE','es_PR','es_PY','es_SV','es_US','es_UY','es_VE'];

  // ═══ 1. Vocabulario base común (válido en todas las variantes) ═══
  console.log('Descargando vocabulario base común...');
  const baseRaws = await pool(FILES.map(f => `${BASE}/${f}`), 8, get);
  const base = new Set(baseRaws.flatMap(parseWords));
  console.log('Base común:', base.size, 'palabras');

  // ═══ 2. Españolismos: palabras añadidas SOLO para la variante de España ═══
  console.log('Descargando regionalismos de España (es_ES)...');
  const esRaws = await pool(FILES.map(f => `${BASE}/l10n/es_ES/${f}`), 8, get);
  const espania = new Set(esRaws.flatMap(parseWords));
  console.log('Palabras específicas de España:', espania.size);

  // ═══ 3. Regionalismos latinoamericanos (20 países) ═══
  const latUrls = [];
  for (const c of LATAM) for (const f of FILES) latUrls.push(`${BASE}/l10n/${c}/${f}`);
  console.log(`Descargando regionalismos de ${LATAM.length} países (${latUrls.length} archivos)...`);
  let done = 0;
  const latRaws = await pool(latUrls, 12, async u => {
    const r = await get(u);
    done++;
    if (done % 60 === 0) console.log(`  ...${done}/${latUrls.length} archivos`);
    return r;
  });
  const latam = new Set(latRaws.flatMap(parseWords));
  console.log('Regionalismos latinoamericanos:', latam.size);

  // ═══ Conjuntos finales ═══
  const latinoValido = new Set([...base, ...latam]);
  const espanolismos = [...espania].filter(w => !latinoValido.has(w));
  console.log('Vocabulario latino válido:', latinoValido.size);
  console.log('Españolismos puros (no existen en LatAm):', espanolismos.length);

  // ═══ 4. Equivalencias curadas ═══
  const glossary = new Map();
  const EQUIV = {
    "coche":"carro","coches":"carros","ordenador":"computadora","ordenadores":"computadoras",
    "móvil":"celular","móviles":"celulares","portátil":"laptop","portátiles":"laptops",
    "zumo":"jugo","zumos":"jugos","patata":"papa","patatas":"papas","judías":"frijoles",
    "melocotón":"durazno","melocotones":"duraznos","albaricoques":"chabacanos",
    "gamberro":"matón","gamberros":"matones","piso":"apartamento","pisos":"apartamentos",
    "ascensor":"elevador","nevera":"refrigerador","grifo":"llave de agua","grifos":"llaves de agua",
    "bolígrafo":"pluma","bolígrafos":"plumas","instituto":"preparatoria",
    "billete":"boleto","billetes":"boletos","aparcamiento":"estacionamiento",
    "maletero":"cajuela","capó":"cofre","furgoneta":"camioneta","gamba":"camarón",
    "gambas":"camarones","calabacín":"calabacita","guisantes":"chícharos",
    "camiseta":"playera","camisetas":"playeras","zapatillas":"tenis","zapatilla":"tenis",
    "sujetador":"brasier","bañador":"traje de baño","bañadores":"trajes de baño",
    "chándal":"ropa deportiva","chándales":"ropa deportiva",
    "rotulador":"plumón","rotuladores":"plumones","pizarra":"pizarrón",
    "bombilla":"foco","bombillas":"focos","enchufe":"contacto","enchufes":"contactos",
    "fregadero":"tarja","fregona":"trapeador","cubo de basura":"bote de basura",
    "neumático":"llanta","neumáticos":"llantas","matrícula":"placas",
    "coger":"tomar","conducir":"manejar","aparcar":"estacionar","andando":"caminando",
    "encender":"prender","fregar":"lavar","currar":"trabajar","molar":"gustar",
    "flipar":"alucinar","guay":"genial","chachi":"genial","majo":"amable",
    "chaval":"muchacho","chavales":"muchachos","crío":"niño","críos":"niños",
    "gilipollas":"idiota","capullo":"tonto","cabrón":"desgraciado","hostia":"caray",
    "joder":"maldición","jodido":"maldito","pasta":"dinero","curro":"trabajo",
    "echar de menos":"extrañar","echar una mano":"dar una mano",
    "hacer la siesta":"dormir la siesta","echar una siesta":"tomar una siesta",
    "hacer footing":"salir a correr","no pasa nada":"no te preocupes",
    "estar como una cabra":"estar loco de remate","¡qué guay!":"¡qué genial!",
    "¡venga!":"¡ándale!","vale":"está bien","en plan":"estilo","a tope":"al máximo",
    "vosotros":"ustedes","vosotras":"ustedes","vuestro":"su","vuestra":"su",
    "vuestros":"sus","vuestras":"sus","habéis":"han","sois":"son","tenéis":"tienen",
    "hacéis":"hacen","podéis":"pueden","queréis":"quieren","decís":"dicen",
    "vais":"van","estáis":"están","sabéis":"saben","creéis":"creen","pensáis":"piensan",
    "sed":"estén","venid":"vengan","haced":"hagan","tened":"tengan","poned":"pongan",
    "decid":"digan","mirad":"miren","escuchad":"escuchen","esperad":"esperen",
    "os lo":"se lo","os la":"se la","os los":"se los","os las":"se las",
    "os dije":"se los dije","os digo":"se les digo","os hablo":"les hablo",
    "os veo":"los veo","os llamo":"los llamo","os habéis":"se han",
    "estáis locos":"están locos","¿qué hacéis?":"¿qué hacen?","sois unos":"son unos",
    "tenéis razón":"tienen razón","habéis visto":"han visto","vais a ver":"van a ver",
    "¿cómo estáis?":"¿cómo están?","¿de dónde sois?":"¿de dónde son?",
    "¿qué queréis?":"¿qué quieren?","¿qué pensáis?":"¿qué piensan?"
  };
  for (const [de, a] of Object.entries(EQUIV)) {
    glossary.set(de.toLowerCase(), { de, a, tipo: /\s/.test(de) ? "frase" : "palabra" });
  }

  // ═══ 5. Morfología automática (conjugaciones) ═══
  const MORPH = {
    "coger":{f:["coger","coges","coge","cogí","cogió","cogemos","cogieron","cogiendo","cogido"],
             t:["tomar","tomas","toma","tomé","tomó","tomamos","tomaron","tomando","tomado"]},
    "conducir":{f:["conducir","conduces","conduce","conduje","condujo","conducimos","condujeron","conduciendo","conducido"],
             t:["manejar","manejas","maneja","manejé","manejó","manejamos","manejaron","manejando","manejado"]},
    "aparcar":{f:["aparcar","aparcas","aparca","aparqué","aparcó","aparcamos","aparcaron","aparcando","aparcado"],
             t:["estacionar","estacionas","estaciona","estacioné","estacionó","estacionamos","estacionaron","estacionando","estacionado"]},
    "andar":{f:["andar","andas","anda","anduve","anduvo","andamos","andando"],
             t:["caminar","caminas","camina","caminé","caminó","caminamos","caminando"]},
    "encender":{f:["encender","enciendes","enciende","encendí","encendió","encendemos","encendieron","encendiendo","encendido"],
             t:["prender","prendes","prende","prendí","prendió","prendimos","prendieron","prendiendo","prendido"]},
    "currar":{f:["currar","curras","curra","curré","curró","curramos","curraron","currando"],
             t:["trabajar","trabajas","trabaja","trabajé","trabajó","trabajamos","trabajaron","trabajando"]},
    "flipar":{f:["flipar","flipas","flipa","flipé","flipó","flipamos","fliparon","flipando","flipado"],
             t:["alucinar","alucinas","alucina","aluciné","alucinó","alucinamos","alucinaron","alucinando","alucinado"]},
    "molar":{f:["molar","molas","mola","molé","moló","molamos","molaron","molando"],
             t:["gustar","gustas","gusta","gusté","gustó","gustamos","gustaron","gustando"]},
    "fregar":{f:["fregar","friegas","friege","fregué","fregó","fregamos","fregaron","fregando","fregado"],
             t:["lavar","lavas","lava","lavé","lavó","lavamos","lavaron","lavando","lavado"]}
  };
  for (const {f, t} of Object.values(MORPH)) {
    f.forEach((w, i) => { if (!glossary.has(w.toLowerCase()))
      glossary.set(w.toLowerCase(), { de: w, a: t[i], tipo: "palabra" }); });
  }

  // ═══ 6. Plurales automáticos (solo si ambas partes son de una palabra) ═══
  const extras = [];
  for (const { de, a } of [...glossary.values()]) {
    if (/\s/.test(de) || /\s/.test(a) || de.endsWith("s")) continue;
    extras.push({ de: de + "s", a: a + "s", tipo: "palabra" });
  }
  for (const e of extras) if (!glossary.has(e.de.toLowerCase())) glossary.set(e.de.toLowerCase(), e);
  console.log('Equivalencias totales:', glossary.size);

  // ═══ 7. Salida ═══
  const result = {
    version: "2.0.0",
    fecha: new Date().toISOString().slice(0, 10),
    licencias: ["rla-es (GPL 3) - listas RAE base + l10n por país", "equivalencias curadas"],
    fuentes: {
      base_comun: BASE,
      espana: BASE + '/l10n/es_ES',
      latinoamerica: LATAM.map(c => c.replace('es_', ''))
    },
    equivalencias: [...glossary.values()],
    vocabulario_latino_valido: [...latinoValido],
    espanolismos_detectados: espanolismos,
    total: glossary.size + latinoValido.size
  };
  fs.writeFileSync('glosario.json', JSON.stringify(result));
  console.log('✅ glosario.json generado:', result.total, 'entradas totales');
  console.log('   - Equivalencias de reemplazo:', glossary.size);
  console.log('   - Vocabulario latino válido (detector):', latinoValido.size);
  console.log('   - Españolismos puros detectados:', espanolismos.length);
})();