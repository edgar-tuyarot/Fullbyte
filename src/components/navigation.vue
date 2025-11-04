<template>
  <div class="navigation-container1">
    <nav
      id="navigation-main"
      role="navigation"
      aria-label="Navegación principal"
      class="navigation"
    >
      <div class="navigation-container">
        <a href="#home">
          <div aria-label="Fullbyte - Inicio" class="navigation-logo">
            <svg
              viewBox="0 0 32 32"
              fill="none"
              xmlns="http://www.w3.org/2000/svg"
              aria-hidden="true"
              class="navigation-logo-icon"
            >
              <path
                d="M16 2L4 8V14C4 22 9 28 16 30C23 28 28 22 28 14V8L16 2Z"
                fill="currentColor"
                opacity="0.2"
              ></path>
              <path
                d="M16 2L4 8V14C4 22 9 28 16 30C23 28 28 22 28 14V8L16 2Z"
                stroke="currentColor"
                stroke-width="2"
                stroke-linejoin="round"
              ></path>
              <path
                d="M12 15L15 18L20 13"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              ></path>
            </svg>
            <span class="navigation-logo-text">Fullbyte</span>
          </div>
        </a>
        <button
          id="navigation-toggle"
          aria-label="Abrir menú de navegación"
          aria-expanded="false"
          aria-controls="navigation-menu"
          type="button"
          class="navigation-toggle"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            aria-hidden="true"
            class="navigation-navigation-toggle-icon1 navigation-toggle-icon-open"
          >
            <path
              fill="none"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 5h16M4 12h16M4 19h16"
            ></path></svg
          ><svg
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            viewBox="0 0 24 24"
            aria-hidden="true"
            class="navigation-navigation-toggle-icon2"
          >
            <path
              fill="none"
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M18 6L6 18M6 6l12 12"
            ></path>
          </svg>
        </button>
        <div id="navigation-menu" class="navigation-menu">
          <ul role="list" class="navigation-list">
            <li class="navigation-item">
              <a href="#soluciones">
                <div class="navigation-link">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    aria-hidden="true"
                    class="navigation-link-icon"
                  >
                    <path
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="m16 18l6-6l-6-6M8 6l-6 6l6 6"
                    ></path>
                  </svg>
                  <span>Soluciones</span>
                </div>
              </a>
            </li>
            <li class="navigation-item">
              <a href="#servicios">
                <div class="navigation-link">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    aria-hidden="true"
                    class="navigation-link-icon"
                  >
                    <path
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.106-3.105c.32-.322.863-.22.983.218a6 6 0 0 1-8.259 7.057l-7.91 7.91a1 1 0 0 1-2.999-3l7.91-7.91a6 6 0 0 1 7.057-8.259c.438.12.54.662.219.984z"
                    ></path>
                  </svg>
                  <span>Servicios</span>
                </div>
              </a>
            </li>
            <li class="navigation-item">
              <a href="#tecnologia">
                <div class="navigation-link">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    aria-hidden="true"
                    class="navigation-link-icon"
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
                  <span>Tecnología</span>
                </div>
              </a>
            </li>
            <li class="navigation-item">
              <a href="#nosotros">
                <div class="navigation-link">
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    aria-hidden="true"
                    class="navigation-link-icon"
                  >
                    <g
                      fill="none"
                      stroke="currentColor"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                    >
                      <path
                        d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2M16 3.128a4 4 0 0 1 0 7.744M22 21v-2a4 4 0 0 0-3-3.87"
                      ></path>
                      <circle cx="9" cy="7" r="4"></circle>
                    </g>
                  </svg>
                  <span>Nosotros</span>
                </div>
              </a>
            </li>
          </ul>
          <div class="navigation-cta">
            <a href="#contacto">
              <div class="btn btn-primary"><span>Contactar</span></div>
            </a>
          </div>
        </div>
      </div>
    </nav>
    <div class="navigation-container2">
      <div class="navigation-container3">
        <DangerousHTML
          html="<style>
  @media (prefers-reduced-motion: reduce) {
  .navigation, .navigation::before, .navigation-logo, .navigation-logo::after, .navigation-logo-icon, .navigation-toggle, .navigation-toggle-icon, .navigation-menu, .navigation-link, .navigation-link::before, .navigation-link::after, .navigation-link-icon {
    transition-duration: 0.01ms;
  }
  }
  </style>"
        ></DangerousHTML>
      </div>
    </div>
    <div class="navigation-container4">
      <div class="navigation-container5">
        <DangerousHTML
          html="<script defer data-name='navigation'>
  (function(){
    const navigationToggle = document.getElementById('navigation-toggle')
    const navigationMenu = document.getElementById('navigation-menu')
    const navigationLinks = navigationMenu.querySelectorAll('.navigation-link')
  
    navigationToggle.addEventListener('click', function () {
      const isExpanded = navigationToggle.getAttribute('aria-expanded') === 'true'
  
      navigationToggle.setAttribute('aria-expanded', !isExpanded)
      navigationMenu.classList.toggle('navigation-menu-open')
  
      if (!isExpanded) {
        navigationToggle.setAttribute('aria-label', 'Cerrar menú de navegación')
        document.body.style.overflow = 'hidden'
      } else {
        navigationToggle.setAttribute('aria-label', 'Abrir menú de navegación')
        document.body.style.overflow = ''
      }
    })
  
    navigationLinks.forEach(function (link) {
      link.addEventListener('click', function () {
        if (window.innerWidth <= 767) {
          navigationToggle.setAttribute('aria-expanded', 'false')
          navigationMenu.classList.remove('navigation-menu-open')
          navigationToggle.setAttribute('aria-label', 'Abrir menú de navegación')
          document.body.style.overflow = ''
        }
      })
    })
  
    window.addEventListener('resize', function () {
      if (window.innerWidth > 767) {
        navigationToggle.setAttribute('aria-expanded', 'false')
        navigationMenu.classList.remove('navigation-menu-open')
        document.body.style.overflow = ''
      }
    })
  
    let lastScrollTop = 0
    const navigation = document.getElementById('navigation-main')
  
    window.addEventListener('scroll', function () {
      const scrollTop = window.pageYOffset || document.documentElement.scrollTop
  
      if (scrollTop > 20) {
        navigation.style.boxShadow = 'var(--shadow-level-2)'
      } else {
        navigation.style.boxShadow = 'none'
      }
  
      lastScrollTop = scrollTop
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
  name: 'Navigation',
  props: {},
  components: {
    DangerousHTML,
  },
}
</script>

<style scoped>
.navigation-container1 {
  display: contents;
}
 
.navigation-navigation-toggle-icon1 {
  top: 50%;
  left: 50%;
  color: var(--color-on-surface);
  position: absolute;
  transform: translate(-50%, -50%);
  transition: opacity var(--animation-duration-fast)
        var(--animation-curve-primary),
      transform var(--animation-duration-fast) var(--animation-curve-primary);
}
 
.navigation-navigation-toggle-icon2 {
  top: 50%;
  left: 50%;
  color: var(--color-on-surface);
  opacity: 0;
  position: absolute;
  transform: translate(-50%, -50%);
  transition: opacity var(--animation-duration-fast)
        var(--animation-curve-primary),
      transform var(--animation-duration-fast) var(--animation-curve-primary);
}
 
.navigation-container2 {
  display: none;
}
 
.navigation-container3 {
  display: contents;
}
 
.navigation-container4 {
  display: none;
}
 
.navigation-container5 {
  display: contents;
}
</style>
