<template>
  <div class="footer-container1">
    <div class="footer-container2">
      <div class="footer-container3">
        <DangerousHTML
          html="<style>
  @media (prefers-reduced-motion: reduce) {
  .footer-bg-decoration::before, .footer-bg-decoration::after, .footer-newsletter-section::before {
    animation: none;
  }
  .footer-trust-badge:hover, .footer-social-link:hover, .footer-contact-icon {
    transform: none;
  }
  }
  </style>"
        ></DangerousHTML>
      </div>
    </div>
    <footer id="footer-fullbyte" class="footer-main">
      <div class="footer-content-wrapper">
        <div class="footer-grid">
          <div class="footer-brand-column">
            <div class="footer-logo-wrapper">
              <div class="footer-logo-accent"></div>
              <h2 class="footer-logo">Fullbyte</h2>
            </div>
            <p class="footer-brand-tagline">
              Transformando tu experiencia tecnológica
              <span v-html="rawcnwk"></span>
            </p>
            <p class="footer-brand-description">
              Soluciones tecnológicas integrales con calidad, profesionalismo y
              atención personalizada en cada paso del proceso.
              <span v-html="raw6vob"></span>
            </p>
            <div class="footer-trust-badges">
              <div class="footer-trust-badge">
                <div class="footer-trust-icon">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                  >
                    <path
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"
                    ></path>
                  </svg>
                </div>
                <span class="footer-trust-text">Servicio Seguro</span>
              </div>
              <div class="footer-trust-badge">
                <div class="footer-trust-icon">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                  >
                    <g
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                    >
                      <path d="M12 6v6l4 2"></path>
                      <circle cx="12" cy="12" r="10"></circle>
                    </g>
                  </svg>
                </div>
                <span class="footer-trust-text">Soporte 24/7</span>
              </div>
            </div>
          </div>
          <div class="footer-nav-column">
            <h3 class="footer-column-title">Servicios</h3>
            <ul class="footer-nav-list">
              <li class="footer-nav-item">
                <a href="#desarrollo">
                  <div class="footer-nav-link">
                    <span>
                      Desarrollo de Sistemas
                      <span v-html="rawt7il"></span>
                    </span>
                  </div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#actualizaciones">
                  <div class="footer-nav-link">
                    <span>
                      Actualizaciones
                      <span v-html="rawoypa"></span>
                    </span>
                  </div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#servicio-tecnico">
                  <div class="footer-nav-link">
                    <span>
                      Servicio Técnico
                      <span v-html="rawz15x"></span>
                    </span>
                  </div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#consultoria">
                  <div class="footer-nav-link"><span>Consultoría IT</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#mantenimiento">
                  <div class="footer-nav-link"><span>Mantenimiento</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#soluciones">
                  <div class="footer-nav-link">
                    <span>
                      Soluciones Personalizadas
                      <span v-html="raw64hk"></span>
                    </span>
                  </div>
                </a>
              </li>
            </ul>
          </div>
          <div class="footer-nav-column">
            <h3 class="footer-column-title">Empresa</h3>
            <ul class="footer-nav-list">
              <li class="footer-nav-item">
                <a href="#nosotros">
                  <div class="footer-nav-link"><span>Sobre Nosotros</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#equipo">
                  <div class="footer-nav-link"><span>Nuestro Equipo</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#casos">
                  <div class="footer-nav-link"><span>Casos de Éxito</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#blog">
                  <div class="footer-nav-link"><span>Blog Técnico</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#carreras">
                  <div class="footer-nav-link"><span>Carreras</span></div>
                </a>
              </li>
              <li class="footer-nav-item">
                <a href="#contacto">
                  <div class="footer-nav-link"><span>Contacto</span></div>
                </a>
              </li>
            </ul>
          </div>
          <div class="footer-contact-column">
            <h3 class="footer-column-title">Contacto</h3>
            <ul class="footer-contact-list">
              <li class="footer-contact-item">
                <div class="footer-contact-icon">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                  >
                    <path
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M13.832 16.568a1 1 0 0 0 1.213-.303l.355-.465A2 2 0 0 1 17 15h3a2 2 0 0 1 2 2v3a2 2 0 0 1-2 2A18 18 0 0 1 2 4a2 2 0 0 1 2-2h3a2 2 0 0 1 2 2v3a2 2 0 0 1-.8 1.6l-.468.351a1 1 0 0 0-.292 1.233a14 14 0 0 0 6.392 6.384"
                    ></path>
                  </svg>
                </div>
                <a href="tel:+5491112345678">
                  <div class="footer-contact-link">
                    <span>
                      +54 911 1234-5678
                      <span v-html="rawgfgk"></span>
                    </span>
                  </div>
                </a>
              </li>
              <li class="footer-contact-item">
                <div class="footer-contact-icon">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                  >
                    <g
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                    >
                      <path d="m22 7l-8.991 5.727a2 2 0 0 1-2.009 0L2 7"></path>
                      <rect width="20" height="16" x="2" y="4" rx="2"></rect>
                    </g>
                  </svg>
                </div>
                <a href="mailto:info@fullbyte.com?subject=">
                  <div class="footer-contact-link">
                    <span>
                      info@fullbyte.com
                      <span v-html="rawr8t1"></span>
                    </span>
                  </div>
                </a>
              </li>
              <li class="footer-contact-item">
                <div class="footer-contact-icon">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                  >
                    <g
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                    >
                      <path
                        d="M17.97 9.304A8 8 0 0 0 2 10c0 4.69 4.887 9.562 7.022 11.468m12.356-4.842a1 1 0 0 0-3.004-3.004l-4.01 4.012a2 2 0 0 0-.506.854l-.837 2.87a.5.5 0 0 0 .62.62l2.87-.837a2 2 0 0 0 .854-.506z"
                      ></path>
                      <circle cx="10" cy="10" r="3"></circle>
                    </g>
                  </svg>
                </div>
                <span class="footer-contact-text">Buenos Aires, Argentina</span>
              </li>
            </ul>
            <div class="footer-social-wrapper">
              <h4 class="footer-social-title">Síguenos</h4>
              <div class="footer-social-links">
                <a href="#facebook">
                  <div aria-label="Facebook" class="footer-social-link">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      width="24"
                      height="24"
                      viewBox="0 0 24 24"
                    >
                      <path
                        fill="none"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"
                      ></path>
                    </svg>
                  </div>
                </a>
                <a href="#twitter">
                  <div aria-label="Twitter" class="footer-social-link">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      width="24"
                      height="24"
                      viewBox="0 0 24 24"
                    >
                      <path
                        fill="none"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M22 4s-.7 2.1-2 3.4c1.6 10-9.4 17.3-18 11.6c2.2.1 4.4-.6 6-2C3 15.5.5 9.6 3 5c2.2 2.6 5.6 4.1 9 4c-.9-4.2 4-6.6 7-3.8c1.1 0 3-1.2 3-1.2"
                      ></path>
                    </svg>
                  </div>
                </a>
                <a href="#linkedin">
                  <div aria-label="LinkedIn" class="footer-social-link">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      width="24"
                      height="24"
                      viewBox="0 0 24 24"
                    >
                      <g
                        fill="none"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                      >
                        <path
                          d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2a2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6M2 9h4v12H2z"
                        ></path>
                        <circle cx="4" cy="4" r="2"></circle>
                      </g>
                    </svg>
                  </div>
                </a>
                <a href="#instagram">
                  <div aria-label="Instagram" class="footer-social-link">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      width="24"
                      height="24"
                      viewBox="0 0 24 24"
                    >
                      <g
                        fill="none"
                        stroke="currentColor"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                      >
                        <rect
                          width="20"
                          height="20"
                          x="2"
                          y="2"
                          rx="5"
                          ry="5"
                        ></rect>
                        <path
                          d="M16 11.37A4 4 0 1 1 12.63 8A4 4 0 0 1 16 11.37m1.5-4.87h.01"
                        ></path>
                      </g>
                    </svg>
                  </div>
                </a>
              </div>
            </div>
          </div>
        </div>
        <div class="footer-newsletter-section">
          <div class="footer-newsletter-content">
            <div class="footer-newsletter-text">
              <h3 class="footer-newsletter-title">Mantente Actualizado</h3>
              <p class="footer-newsletter-description">
                Recibe las últimas novedades tecnológicas y consejos de nuestros
                expertos.
                <span v-html="raw5m82"></span>
              </p>
            </div>
            <form
              aria-label="Formulario de suscripción al newsletter"
              class="footer-newsletter-form"
            >
              <div class="footer-newsletter-input-wrapper">
                <input
                  type="email"
                  id="footer-newsletter-email"
                  placeholder="tu@email.com"
                  required="true"
                  aria-label="Email para suscripción"
                  class="footer-newsletter-input"
                />
                <button
                  type="submit"
                  class="footer-newsletter-btn btn btn-primary"
                >
                  Suscribirse
                  <span v-html="rawwye2"></span>
                </button>
              </div>
              <p class="footer-newsletter-privacy">
                Al suscribirte, aceptas nuestra política de privacidad.
                <span v-html="raw6db0"></span>
              </p>
            </form>
          </div>
        </div>
        <div class="footer-decoration-line"></div>
        <div class="footer-bottom">
          <div class="footer-bottom-content">
            <p class="footer-copyright">
              © 2025 Fullbyte. Todos los derechos reservados.
              <span v-html="raw1srj"></span>
            </p>
            <div class="footer-legal-links">
              <a href="#privacidad">
                <div class="footer-legal-link">
                  <span>
                    Política de Privacidad
                    <span v-html="raw49xe"></span>
                  </span>
                </div>
              </a>
              <span class="footer-legal-separator">•</span>
              <a href="#terminos">
                <div class="footer-legal-link">
                  <span>Términos de Servicio</span>
                </div>
              </a>
              <span class="footer-legal-separator">•</span>
              <a href="#cookies">
                <div class="footer-legal-link"><span>Cookies</span></div>
              </a>
            </div>
          </div>
        </div>
      </div>
      <div aria-hidden="true" class="footer-bg-decoration"></div>
    </footer>
    <div class="footer-container4">
      <div class="footer-container5">
        <DangerousHTML
          html="<style>
          @keyframes footer-pulse {0%,100% {transform: scale(1) translateY(0);
  opacity: 0.6;}
  50% {transform: scale(1.1) translateY(-20px);
  opacity: 0.8;}}@keyframes footer-newsletter-float {0%,100% {transform: translate(0, 0) scale(1);}
  50% {transform: translate(-20px, -20px) scale(1.1);}}
          </style> "
        ></DangerousHTML>
      </div>
    </div>
    <div class="footer-container6">
      <div class="footer-container7">
        <DangerousHTML
          html="<script defer data-name='footer'>
  (function(){
    // Form submission handler with validation
    const footerForm = document.querySelector('.footer-newsletter-form')
    const footerEmailInput = document.getElementById('footer-newsletter-email')
  
    if (footerForm && footerEmailInput) {
      footerForm.addEventListener('submit', function (event) {
        event.preventDefault()
  
        const emailValue = footerEmailInput.value.trim()
  
        // Email validation
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  
        if (!emailRegex.test(emailValue)) {
          footerEmailInput.style.borderColor = 'var(--color-accent)'
          footerEmailInput.focus()
  
          setTimeout(function () {
            footerEmailInput.style.borderColor = ''
          }, 2000)
  
          return
        }
  
        // Success state
        const submitBtn = footerForm.querySelector('.footer-newsletter-btn')
        const originalText = submitBtn.textContent
  
        submitBtn.textContent = '¡Suscrito!'
        submitBtn.disabled = true
        submitBtn.style.opacity = '0.7'
  
        footerEmailInput.style.borderColor = 'var(--color-primary)'
  
        // Reset form after delay
        setTimeout(function () {
          footerEmailInput.value = ''
          submitBtn.textContent = originalText
          submitBtn.disabled = false
          submitBtn.style.opacity = ''
          footerEmailInput.style.borderColor = ''
        }, 3000)
      })
    }
  
    // Intersection Observer for fade-in animation
    const footerObserver = new IntersectionObserver(
      function (entries) {
        entries.forEach(function (entry) {
          if (entry.isIntersecting) {
            entry.target.style.opacity = '1'
            entry.target.style.transform = 'translateY(0)'
          }
        })
      },
      {
        threshold: 0.1,
        rootMargin: '0px 0px -50px 0px',
      }
    )
  
    // Animate footer columns on scroll
    const footerColumns = document.querySelectorAll(
      '.footer-nav-column, .footer-contact-column, .footer-brand-column'
    )
    footerColumns.forEach(function (column) {
      column.style.opacity = '0'
      column.style.transform = 'translateY(30px)'
      column.style.transition = 'opacity 0.6s ease-out, transform 0.6s ease-out'
      footerObserver.observe(column)
    })
  
    // Newsletter section animation
    const newsletterSection = document.querySelector('.footer-newsletter-section')
    if (newsletterSection) {
      newsletterSection.style.opacity = '0'
      newsletterSection.style.transform = 'translateY(30px)'
      newsletterSection.style.transition =
        'opacity 0.8s ease-out, transform 0.8s ease-out'
      footerObserver.observe(newsletterSection)
    }
  
    // Add smooth hover effect to social links
    const socialLinks = document.querySelectorAll('.footer-social-link')
    socialLinks.forEach(function (link) {
      link.addEventListener('mouseenter', function () {
        this.style.transform = 'translateY(-3px) rotate(-5deg)'
      })
  
      link.addEventListener('mouseleave', function () {
        this.style.transform = ''
      })
    })
  })()
  </script>"
        ></DangerousHTML>
      </div>
    </div>
  </div>
</template>

<script>
import DangerousHTML from 'dangerous-html/vue'

export default {
  name: 'Footer',
  props: {},
  components: {
    DangerousHTML,
  },
  data() {
    return {
      rawcnwk: ' ',
      raw6vob: ' ',
      rawt7il: ' ',
      rawoypa: ' ',
      rawz15x: ' ',
      raw64hk: ' ',
      rawgfgk: ' ',
      rawr8t1: ' ',
      raw5m82: ' ',
      rawwye2: ' ',
      raw6db0: ' ',
      raw1srj: ' ',
      raw49xe: ' ',
    }
  },
}
</script>

<style scoped>
.footer-container1 {
  display: contents;
}
 
.footer-container2 {
  display: none;
}
 
.footer-container3 {
  display: contents;
}
 
.footer-container4 {
  display: none;
}
 
.footer-container5 {
  display: contents;
}
 
.footer-container6 {
  display: none;
}
 
.footer-container7 {
  display: contents;
}
</style>
