const menu = document.querySelector('#menu');
const nav = document.querySelector('#nav');
const mobile = matchMedia('(max-width: 760px)');

function closeMenu() {
  menu.setAttribute('aria-expanded', 'false');
  nav.classList.remove('open');
}
function syncMenu() {
  menu.hidden = !mobile.matches;
  closeMenu();
}
menu.parentElement.classList.add('js');
syncMenu();
mobile.addEventListener('change', syncMenu);
menu.addEventListener('click', () => {
  menu.setAttribute('aria-expanded', String(nav.classList.toggle('open')));
});
nav.addEventListener('click', event => {
  if (event.target.closest('a')) closeMenu();
});
document.addEventListener('keydown', event => {
  if (event.key === 'Escape' && nav.classList.contains('open')) {
    closeMenu();
    menu.focus();
  }
});

const gallery = document.querySelector('.gallery');
const slides = [...gallery.children];
const galleryPrev = document.querySelector('#gallery-prev');
const galleryNext = document.querySelector('#gallery-next');
const galleryCount = document.querySelector('#gallery-count');
const motion = matchMedia('(prefers-reduced-motion: reduce)');

function slideLeft(index) {
  return slides[index].offsetLeft - slides[0].offsetLeft;
}
function updateGallery() {
  const current = slides.reduce((best, _, i) =>
    Math.abs(slideLeft(i) - gallery.scrollLeft) < Math.abs(slideLeft(best) - gallery.scrollLeft) ? i : best, 0);
  galleryCount.textContent = `${current + 1} / ${slides.length}`;
  galleryPrev.disabled = gallery.scrollLeft < 2;
  galleryNext.disabled = gallery.scrollLeft >= gallery.scrollWidth - gallery.clientWidth - 2;
}
function moveGallery(direction) {
  const step = slideLeft(1);
  const index = Math.max(0, Math.min(slides.length - 1, Math.round(gallery.scrollLeft / step) + direction));
  gallery.scrollTo({ left: slideLeft(index), behavior: motion.matches ? 'instant' : 'smooth' });
}
galleryPrev.addEventListener('click', () => moveGallery(-1));
galleryNext.addEventListener('click', () => moveGallery(1));
gallery.addEventListener('scroll', updateGallery, { passive: true });
window.addEventListener('resize', updateGallery);
updateGallery();

const viewer = document.querySelector('#viewer');
const photo = document.querySelector('#viewer-image');
const viewerBody = document.querySelector('.viewer-body');
const zoom = document.querySelector('#viewer-zoom');
let selected = 0;
let opener;
let touchStart;

function setZoom(on) {
  viewerBody.classList.toggle('zoomed', on);
  zoom.setAttribute('aria-pressed', String(on));
  zoom.textContent = on ? 'Уменьшить' : 'Увеличить';
  viewerBody.scrollTo(0, 0);
}
function showReview(index) {
  selected = (index + slides.length) % slides.length;
  const link = slides[selected].querySelector('a');
  photo.src = link.href;
  photo.alt = link.querySelector('img').alt;
  document.querySelector('#viewer-count').textContent = `${selected + 1} / ${slides.length}`;
  setZoom(false);
}
slides.forEach((slide, index) => {
  const link = slide.querySelector('a');
  link.addEventListener('click', event => {
    if (!viewer.showModal || event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
    event.preventDefault();
    opener = link;
    showReview(index);
    viewer.showModal();
  });
});
document.querySelector('#viewer-close').addEventListener('click', () => viewer.close());
document.querySelector('#viewer-prev').addEventListener('click', () => showReview(selected - 1));
document.querySelector('#viewer-next').addEventListener('click', () => showReview(selected + 1));
zoom.addEventListener('click', () => setZoom(!viewerBody.classList.contains('zoomed')));
viewer.addEventListener('click', event => { if (event.target === viewer) viewer.close(); });
viewer.addEventListener('close', () => opener?.focus({ preventScroll: true }));
viewer.addEventListener('keydown', event => {
  if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
    event.preventDefault();
    showReview(selected + (event.key === 'ArrowLeft' ? -1 : 1));
  }
});
viewerBody.addEventListener('touchstart', event => {
  touchStart = event.touches.length === 1 ? event.touches[0] : null;
}, { passive: true });
viewerBody.addEventListener('touchend', event => {
  if (!touchStart || viewerBody.classList.contains('zoomed')) return;
  const end = event.changedTouches[0];
  const dx = end.clientX - touchStart.clientX;
  const dy = end.clientY - touchStart.clientY;
  if (Math.abs(dx) > 45 && Math.abs(dx) > Math.abs(dy) * 1.4) showReview(selected + (dx > 0 ? -1 : 1));
  touchStart = null;
}, { passive: true });
