<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Musical Instruments Slideshow</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@splidejs/splide@4.1.4/dist/css/splide.min.css">
<style>
  body { margin: 0; padding: 24px 16px; background: #14110f; color: #f3ece4; font-family: Georgia, "Times New Roman", serif; }
  .wrap { max-width: 900px; margin: 0 auto; }
  h1 { text-align: center; font-weight: normal; letter-spacing: 1px; margin: 0 0 20px; }
  .slide-box { position: relative; }
  .caption { position: absolute; left: 0; right: 0; bottom: 0; padding: 28px 24px 18px;
    background: linear-gradient(transparent, rgba(0,0,0,.82)); }
  .caption h2 { margin: 0 0 6px; font-size: 1.6rem; }
  .caption p { margin: 0; font-size: 1rem; line-height: 1.45; max-width: 640px; color: #e6dccf; }
  #thumbnail-slider { margin-top: 12px; }
  #thumbnail-slider .splide__slide { opacity: .55; border: 2px solid transparent; border-radius: 4px; overflow: hidden; }
  #thumbnail-slider .splide__slide.is-active { opacity: 1; border-color: #d9a441; }
  @media (max-width: 640px) { .caption h2 { font-size: 1.2rem; } .caption p { font-size: .85rem; } }
</style>
</head>
<body>
<div class="wrap">
  <h1>Musical Instruments</h1>

  <section id="main-slider" class="splide" aria-label="Instrument gallery">
    <div class="splide__track"><ul class="splide__list" id="main-list"></ul></div>
  </section>

  <section id="thumbnail-slider" class="splide" aria-label="Instrument thumbnails">
    <div class="splide__track"><ul class="splide__list" id="thumb-list"></ul></div>
  </section>
</div>

<script src="https://cdn.jsdelivr.net/npm/@splidejs/splide@4.1.4/dist/js/splide.min.js"></script>
<script>
  // Simple illustrated slides (inline SVG), so no external images are needed.
  function bg(c1, c2, inner) {
    return '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 400">' +
      '<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1">' +
      '<stop offset="0" stop-color="' + c1 + '"/><stop offset="1" stop-color="' + c2 + '"/></linearGradient></defs>' +
      '<rect width="800" height="400" fill="url(#g)"/>' + inner + '</svg>';
  }

  var pianoKeys = '';
  for (var i = 0; i < 14; i++) pianoKeys += '<rect x="' + (160 + i * 34) + '" y="110" width="34" height="170" fill="#fff" stroke="#222"/>';
  [0,1,3,4,5,7,8,10,11,12].forEach(function (k) {
    pianoKeys += '<rect x="' + (160 + k * 34 + 24) + '" y="110" width="20" height="105" fill="#111"/>';
  });

  var instruments = [
    {
      name: 'Piano',
      desc: 'A keyboard instrument with 88 keys. Pressing a key makes a felt hammer strike steel strings, producing rich notes that can be played softly or loudly.',
      svg: bg('#2b3a55', '#0f1722', '<rect x="140" y="90" width="520" height="210" rx="8" fill="#1a1a1a"/>' + pianoKeys)
    },
    {
      name: 'Acoustic Guitar',
      desc: 'A six-string instrument played by strumming or plucking. Its hollow wooden body amplifies the vibration of the strings, making it a favorite in folk, pop and rock.',
      svg: bg('#5a3a1e', '#1f130a',
        '<g transform="rotate(-35 400 200)">' +
        '<rect x="395" y="20" width="22" height="190" fill="#3b2412"/>' +
        '<rect x="388" y="5" width="36" height="40" rx="6" fill="#24150a"/>' +
        '<ellipse cx="405" cy="260" rx="85" ry="75" fill="#c9843c"/>' +
        '<ellipse cx="405" cy="195" rx="62" ry="55" fill="#c9843c"/>' +
        '<circle cx="405" cy="235" r="26" fill="#1a0f06"/>' +
        '<rect x="375" y="285" width="60" height="9" fill="#24150a"/>' +
        '<g stroke="#ddd" stroke-width="1.5"><line x1="398" y1="30" x2="398" y2="288"/><line x1="404" y1="30" x2="404" y2="288"/><line x1="410" y1="30" x2="410" y2="288"/><line x1="416" y1="30" x2="416" y2="288"/></g>' +
        '</g>')
    },
    {
      name: 'Violin',
      desc: 'A bowed string instrument with four strings tuned in fifths. It has a warm, singing tone and is the leading voice of the orchestra and many solo concertos.',
      svg: bg('#4a1f2b', '#170810',
        '<g transform="rotate(-20 400 200)">' +
        '<rect x="392" y="30" width="16" height="140" fill="#1a0c08"/>' +
        '<path d="M400 30 q-18 -14 -4 -26 q16 -8 20 8" fill="none" stroke="#c9843c" stroke-width="7"/>' +
        '<path d="M400 160 C340 160 335 205 360 220 C325 240 330 320 400 330 C470 320 475 240 440 220 C465 205 460 160 400 160Z" fill="#a8531f"/>' +
        '<path d="M368 245 q-6 22 4 34 M432 245 q6 22 -4 34" stroke="#1a0c08" stroke-width="5" fill="none"/>' +
        '<rect x="382" y="305" width="36" height="6" fill="#1a0c08"/>' +
        '</g>' +
        '<line x1="520" y1="90" x2="250" y2="330" stroke="#e8d9b8" stroke-width="4"/>' +
        '<line x1="520" y1="90" x2="250" y2="330" stroke="#6b4a2a" stroke-width="1" stroke-dasharray="3 5"/>')
    },
    {
      name: 'Drum Kit',
      desc: 'A set of drums and cymbals played with sticks and pedals. It keeps the rhythm and drives the energy of almost every band, from jazz to heavy metal.',
      svg: bg('#3a1f1f', '#120808',
        '<ellipse cx="400" cy="250" rx="90" ry="26" fill="#d94b3d"/><rect x="310" y="250" width="180" height="80" fill="#a8302a"/><ellipse cx="400" cy="330" rx="90" ry="26" fill="#a8302a"/>' +
        '<ellipse cx="260" cy="200" rx="55" ry="16" fill="#eee"/><rect x="205" y="200" width="110" height="50" fill="#c44"/>' +
        '<ellipse cx="540" cy="200" rx="55" ry="16" fill="#eee"/><rect x="485" y="200" width="110" height="50" fill="#c44"/>' +
        '<ellipse cx="170" cy="120" rx="70" ry="10" fill="#e3b341"/><line x1="170" y1="120" x2="170" y2="300" stroke="#999" stroke-width="4"/>' +
        '<ellipse cx="630" cy="110" rx="70" ry="10" fill="#e3b341"/><line x1="630" y1="110" x2="630" y2="300" stroke="#999" stroke-width="4"/>' +
        '<line x1="330" y1="70" x2="380" y2="160" stroke="#ddd" stroke-width="7" stroke-linecap="round"/>' +
        '<line x1="470" y1="70" x2="420" y2="160" stroke="#ddd" stroke-width="7" stroke-linecap="round"/>')
    },
    {
      name: 'Trumpet',
      desc: 'A brass instrument with three valves and a bright, powerful sound. The player buzzes their lips into a mouthpiece to make notes. It is central to jazz and orchestral music.',
      svg: bg('#4a3b12', '#171205',
        '<g fill="none" stroke="#e3b341" stroke-width="12" stroke-linecap="round">' +
        '<path d="M150 230 H520"/><path d="M150 180 H520"/>' +
        '<path d="M520 230 a25 25 0 0 0 0 -50" /><path d="M150 230 a25 25 0 0 1 0 -50"/>' +
        '<path d="M520 205 H590"/></g>' +
        '<path d="M590 205 L690 140 L690 270 Z" fill="#e3b341"/>' +
        '<rect x="110" y="196" width="40" height="18" rx="8" fill="#c9972a"/>' +
        '<g fill="#8a6a1a"><rect x="300" y="140" width="14" height="40"/><rect x="340" y="140" width="14" height="40"/><rect x="380" y="140" width="14" height="40"/></g>' +
        '<g fill="#f5e3a1"><circle cx="307" cy="135" r="9"/><circle cx="347" cy="135" r="9"/><circle cx="387" cy="135" r="9"/></g>')
    },
    {
      name: 'Flute',
      desc: 'A woodwind instrument held sideways. The player blows across a hole near one end, and the air splits to create a clear, airy tone. Keys cover holes to change the pitch.',
      svg: bg('#1f3b4a', '#08141a',
        '<rect x="90" y="185" width="620" height="30" rx="15" fill="#d8dde2"/>' +
        '<rect x="90" y="185" width="620" height="10" rx="5" fill="#fff" opacity=".5"/>' +
        '<ellipse cx="170" cy="200" rx="14" ry="8" fill="#6c757d"/>' +
        '<g fill="#8f99a3">' +
        '<circle cx="270" cy="200" r="11"/><circle cx="330" cy="200" r="11"/><circle cx="390" cy="200" r="11"/>' +
        '<circle cx="480" cy="200" r="11"/><circle cx="540" cy="200" r="11"/><circle cx="600" cy="200" r="11"/></g>' +
        '<g stroke="#8f99a3" stroke-width="3"><line x1="270" y1="190" x2="270" y2="170"/><line x1="390" y1="190" x2="390" y2="170"/><line x1="540" y1="190" x2="540" y2="170"/></g>')
    }
  ];

  var mainList = document.getElementById('main-list');
  var thumbList = document.getElementById('thumb-list');

  instruments.forEach(function (it) {
    var src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(it.svg);

    var li = document.createElement('li');
    li.className = 'splide__slide';
    li.innerHTML =
      '<div class="slide-box"><img src="' + src + '" alt="' + it.name + '">' +
      '<div class="caption"><h2>' + it.name + '</h2><p>' + it.desc + '</p></div></div>';
    mainList.appendChild(li);

    var t = document.createElement('li');
    t.className = 'splide__slide';
    t.innerHTML = '<img src="' + src + '" alt="' + it.name + '">';
    thumbList.appendChild(t);
  });

  var main = new Splide('#main-slider', {
    type       : 'fade',
    heightRatio: 0.5,
    pagination : false,
    arrows     : false,
    cover      : true,
  });

  var thumbnails = new Splide('#thumbnail-slider', {
    rewind          : true,
    fixedWidth      : 104,
    fixedHeight     : 58,
    isNavigation    : true,
    gap             : 10,
    focus           : 'center',
    pagination      : false,
    cover           : true,
    dragMinThreshold: {
      mouse: 4,
      touch: 10,
    },
    breakpoints : {
      640: {
        fixedWidth  : 66,
        fixedHeight : 38,
      },
    },
  });

  main.sync(thumbnails);
  main.mount();
  thumbnails.mount();
</script>
</body>
</html>
