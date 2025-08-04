# 🛡️ Login System con Django

Este es un sistema básico de autenticación de usuarios construido con **Django**, que permite el registro, inicio de sesión, cierre de sesión y acceso restringido a páginas protegidas. Es ideal para aprender los fundamentos de la autenticación en Django o como base para proyectos más grandes.
 
📦 **Repositorio**: [https://github.com/fgtamez/LoginSystem](https://github.com/fgtamez/LoginSystem)

---

## ✨ Funcionalidades

- ✅ Registro de nuevos usuarios
- ✅ Inicio de sesión con validación
- ✅ Cierre de sesión seguro
- ✅ Página de bienvenida protegida (solo para usuarios autenticados)
- ✅ Formularios personalizados con Django
- ✅ Diseño simple y funcional con HTML/CSS básico

---

## 🚀 Tecnologías utilizadas

- **Python** (3.10+)
- **Django** (4.2+)
- HTML5
- CSS3
- SQLite (base de datos por defecto)

---

## 📦 Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

- Python 3.8 o superior
- Pip (gestor de paquetes de Python)
- Git (opcional, para clonar el repositorio)

---

## 📥 Cómo instalar y ejecutar el proyecto

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/fgtamez/LoginSystem.git
   cd LoginSystem
   ```

2. **Crea un entorno virtual (recomendado):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```

3. **Instala las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Aplica las migraciones:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Crea un superusuario (opcional, para acceder al admin):**
   ```bash
   python manage.py createsuperuser
   ```

6. **Ejecuta el servidor de desarrollo:**
   ```bash
   python manage.py runserver
   ```

7. **Abre tu navegador y ve a:**
   ```
   http://127.0.0.1:8000/
   ```

---

## 🧭 Estructura del proyecto

```
LoginSystem/
├── loginApp/               # Aplicación principal de autenticación
│   ├── views.py            # Maneja registro, login y logout
│   ├── forms.py            # Formularios personalizados
│   └── urls.py             # Rutas de la app
├── LoginSystem/            # Configuración principal del proyecto
│   └── urls.py             # URLs principales
├── templates/              # Plantillas HTML
│   ├── register.html
│   ├── login.html
│   └── welcome.html
├── static/                 # Archivos estáticos (CSS)
├── manage.py
├── requirements.txt        # Dependencias de Python
└── README.md
```

---

## 🔐 Notas de seguridad

- Este sistema usa autenticación básica de Django.
- No se recomienda usar en producción sin configurar HTTPS, variables de entorno y una base de datos más robusta (como PostgreSQL).
- Las contraseñas se almacenan encriptadas con `PBKDF2` (por defecto en Django).

---

## 🌱 Futuras mejoras

- [ ] Recuperación de contraseña por correo
- [ ] Verificación de email al registrarse
- [ ] Panel de perfil de usuario
- [ ] Diseño responsive con Bootstrap

---

## 🤝 Contribuir

Si deseas mejorar este proyecto, ¡tu ayuda es bienvenida! Puedes:

1. Hacer un **fork** del repositorio
2. Crear una nueva rama (`git checkout -b feature/nueva-funcion`)
3. Hacer commit de tus cambios (`git commit -m "Agrega nueva función"`)
4. Hacer push a la rama (`git push origin feature/nueva-funcion`)
5. Crear un **Pull Request**

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**.  
Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

## 📬 Contacto

¿Tienes dudas o sugerencias?  
📧 Únete o escríbeme: [https://github.com/fgtamez](https://github.com/fgtamez)

✨ ¡Gracias por visitar el proyecto!


