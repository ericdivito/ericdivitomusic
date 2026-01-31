(function(){
  const year = document.getElementById('year');
  if(year) year.textContent = new Date().getFullYear();

  const nav = document.getElementById('siteNav');
  const toggle = document.getElementById('navToggle');

  function closeNav(){
    if(!nav || !toggle) return;
    nav.classList.remove('nav--open');
    toggle.setAttribute('aria-expanded', 'false');
  }

  if(toggle && nav){
    toggle.addEventListener('click', () => {
      const isOpen = nav.classList.toggle('nav--open');
      toggle.setAttribute('aria-expanded', String(isOpen));
    });

    nav.addEventListener('click', (e) => {
      const t = e.target;
      if(t && t.tagName === 'A') closeNav();
    });

    document.addEventListener('keydown', (e) => {
      if(e.key === 'Escape') closeNav();
    });
  }

  const form = document.getElementById('contactForm');
