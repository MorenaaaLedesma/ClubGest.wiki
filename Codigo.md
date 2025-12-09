from flask import Flask, render_template, request, jsonify, session, redirect, url_for, flash
import mysql.connector
from mysql.connector import Error
import os
from datetime import datetime

app = Flask(__name__)
app.secret_key = 'clave-secreta-adm[text](url)
***
in-club-barrial-2024'

# CONFIGURACIÓN MYSQL - XAMPP
DB_CONFIG = {
    'host': 'localhost',
    'user': 'root',           # Usuario por defecto XAMPP
    'password': '',           # Contraseña por defecto (vacía)
    'database': 'club_barrial'  # Tu base de datos
}

# NOMBRES EXACTOS DE TUS TABLAS
TABLA_SOCIOS = 'socios'
TABLA_INSCRIPCIONES = 'inscripciones'  # ¡OJO! En tu imagen dice "inscriptions" en el título pero "inscripciones" en el CREATE
TABLA_ACTIVIDADES = 'actividades'
TABLA_USUARIOS = 'usuarios'

# Configuración de administrador (usaremos la tabla usuarios)
ADMIN_EMAIL = '[admin@club.com](mailto:admin@club.com)'  # Cambia esto según tu usuario en la tabla
ADMIN_PASSWORD = 'admin123'

def get_db_connection():
    """Obtener conexión a MySQL"""
    try:
        conn = mysql.connector.connect(**DB_CONFIG)
        return conn
    except Error as e:
        print(f"❌ Error conectando a MySQL: {e}")
        print("📌 Verifica que XAMPP esté corriendo y la BD 'club_barrial' exista")
        return None

def execute_query(query, params=None, fetch_one=False, fetch_all=False):
    """Ejecutar consulta en MySQL"""
    conn = get_db_connection()
    if conn is None:
        return None
    
    cursor = conn.cursor(dictionary=True)
    try:
        cursor.execute(query, params or ())
        
        if fetch_one:
            result = cursor.fetchone()
        elif fetch_all:
            result = cursor.fetchall()
        else:
            conn.commit()
            result = cursor.lastrowid
        
        cursor.close()
        conn.close()
        return result
        
    except Error as e:
        print(f"❌ Error en consulta MySQL: {e}")
        print(f"📌 Consulta: {query}")
        conn.rollback()
        cursor.close()
        conn.close()
        return None

# Middleware para verificar autenticación
@app.before_request
def before_request():
    allowed_paths = ['/', '/inscripciones', '/api/socios', '/procesar-inscripcion', 
                     '/login', '/logout', '/actividades', '/informacion', '/sobre-sistema',
                     '/static']
    
    if request.path not in allowed_paths and not request.path.startswith('/static'):
        if 'admin_logged_in' not in session:
            return redirect(url_for('login'))

# ==================== RUTAS PÚBLICAS ====================
@app.route('/')
def index():
    """Página principal"""
    # Obtener estadísticas para mostrar
    total_socios = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_SOCIOS}", fetch_one=True)
    total_inscripciones = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_INSCRIPCIONES}", fetch_one=True)
    total_actividades = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_ACTIVIDADES} WHERE activo = 1", fetch_one=True)
    
    return render_template('index.html',
                         total_socios=total_socios['total'] if total_socios else 0,
                         total_inscripciones=total_inscripciones['total'] if total_inscripciones else 0,
                         total_actividades=total_actividades['total'] if total_actividades else 0)

@app.route('/inscripciones')
def mostrar_inscripciones():
    """Formulario público de inscripciones"""
    # Obtener actividades activas para el select
    actividades = execute_query(
        f"SELECT id, actividad_deporte, dia, horario, capacidad FROM {TABLA_ACTIVIDADES} WHERE activo = 1 ORDER BY dia, horario",
        fetch_all=True
    ) or []
    return render_template('inscripciones.html', actividades=actividades)

@app.route('/api/socios')
def obtener_socios():
    """API para obtener lista de socios (para autocompletar)"""
    socios = execute_query(
        f"SELECT dni, nombre, telefono, fecha_nacimiento FROM {TABLA_SOCIOS} ORDER BY nombre",
        fetch_all=True
    ) or []
    
    # Formatear para el formulario
    resultado = []
    for socio in socios:
        resultado.append({
            'dni': socio['dni'],
            'nombre': socio['nombre'],
            'telefono': socio['telefono'] or '',
            'fecha_nacimiento': str(socio['fecha_nacimiento']) if socio['fecha_nacimiento'] else ''
        })
    
    return jsonify(resultado)

@app.route('/api/actividades')
def obtener_actividades():
    """API para obtener actividades activas"""
    actividades = execute_query(
        f"SELECT id, actividad_deporte, dia, horario, descripcion, lugar, capacidad FROM {TABLA_ACTIVIDADES} WHERE activo = 1",
        fetch_all=True
    ) or []
    return jsonify(actividades)

@app.route('/procesar-inscripcion', methods=['POST'])
def procesar_inscripcion():
    """Procesar inscripción - USA TUS CAMPOS EXACTOS"""
    try:
        # Obtener datos del formulario
        datos = (
            request.form.get('nombre'),
            request.form.get('dni'),
            request.form.get('telefono'),
            request.form.get('actividad_id'),  # id_actividad en tu tabla
            'activa'  # estado por defecto
        )
        
        # CONSULTA EXACTA PARA TU TABLA INSCRIPCIONES
        query = f'''
        INSERT INTO {TABLA_INSCRIPCIONES} 
        (nombre, dni, telefono, id_actividad, estado)
        VALUES (%s, %s, %s, %s, %s)
        '''
        
        inscripcion_id = execute_query(query, datos)
        
        if inscripcion_id:
            return jsonify({
                'success': True,
                'message': '✅ Inscripción registrada exitosamente',
                'id': inscripcion_id
            })
        else:
            return jsonify({
                'success': False,
                'message': '❌ Error al guardar en la base de datos'
            }), 500
            
    except Exception as e:
        return jsonify({
            'success': False,
            'message': f'❌ Error: {str(e)}'
        }), 500

# ==================== RUTAS DE ADMINISTRACIÓN ====================
@app.route('/login', methods=['GET', 'POST'])
def login():
    """Página de login - USA TU TABLA USUARIOS"""
    if request.method == 'POST':
        email = request.form.get('username')  # En tu formulario es username, pero en BD es email
        password = request.form.get('password')
        
        # Verificar en la tabla USUARIOS
        user = execute_query(
            f"SELECT * FROM {TABLA_USUARIOS} WHERE email = %s AND password = %s",
            (email, password),
            fetch_one=True
        )
        
        if user:
            session['admin_logged_in'] = True
            session['admin_email'] = user['email']
            session['admin_nombre'] = user['nombre']
            session['admin_id'] = user['id']
            flash('✅ Inicio de sesión exitoso', 'success')
            return redirect(url_for('admin_dashboard'))
        else:
            flash('❌ Email o contraseña incorrectos', 'error')
    
    return render_template('login.html')

@app.route('/logout')
def logout():
    """Cerrar sesión"""
    session.clear()
    flash('🔒 Sesión cerrada exitosamente', 'info')
    return redirect(url_for('index'))

@app.route('/admin')
def admin_dashboard():
    """Panel de control del administrador"""
    if 'admin_logged_in' not in session:
        return redirect(url_for('login'))
    
    # Obtener estadísticas
    total_socios = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_SOCIOS}", fetch_one=True)
    total_inscripciones = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_INSCRIPCIONES}", fetch_one=True)
    total_actividades = execute_query(f"SELECT COUNT(*) as total FROM {TABLA_ACTIVIDADES} WHERE activo = 1", fetch_one=True)
    
    # Últimas inscripciones con nombre de actividad
    ultimas_inscripciones = execute_query('''
    SELECT i.*, a.actividad_deporte 
    FROM inscripciones i 
    LEFT JOIN actividades a ON i.id_actividad = [a.id](http://a.id/) 
    ORDER BY i.fecha_inscription DESC 
    LIMIT 10
    ''', fetch_all=True) or []
    
    return render_template('admin_dashboard.html',
                         total_socios=total_socios['total'] if total_socios else 0,
                         total_inscripciones=total_inscripciones['total'] if total_inscripciones else 0,
                         total_actividades=total_actividades['total'] if total_actividades else 0,
                         ultimas_inscripciones=ultimas_inscripciones,
                         admin_nombre=session.get('admin_nombre', 'Administrador'))

@app.route('/admin/socios')
def admin_socios():
    """Gestión de socios - USA TU TABLA SOCIOS"""
    if 'admin_logged_in' not in session:
        return redirect(url_for('login'))
    
    socios = execute_query(
        f"SELECT * FROM {TABLA_SOCIOS} ORDER BY nombre",
        fetch_all=True
    ) or []
    
    return render_template('socios.html', socios=socios)

@app.route('/admin/inscripciones')
def admin_inscripciones():
    """Ver todas las inscripciones - CON JOIN PARA ACTIVIDAD"""
    if 'admin_logged_in' not in session:
        return redirect(url_for('login'))
    
    inscripciones = execute_query('''
    SELECT i.*, a.actividad_deporte, a.dia, a.horario 
    FROM inscripciones i 
    LEFT JOIN actividades a ON i.id_actividad = [a.id](http://a.id/) 
    ORDER BY i.fecha_inscription DESC
    ''', fetch_all=True) or []
    
    return render_template('lista_inscripciones.html', inscripciones=inscripciones)

@app.route('/admin/actividades')
def admin_actividades():
    """Gestión de actividades - USA TU TABLA ACTIVIDADES"""
    if 'admin_logged_in' not in session:
        return redirect(url_for('login'))
    
    actividades = execute_query(
        f"SELECT * FROM {TABLA_ACTIVIDADES} ORDER BY dia, horario",
        fetch_all=True
    ) or []
    
    return render_template('actividades.html', actividades=actividades)

# ==================== CRUD SOCIOS ====================
@app.route('/admin/agregar-socio', methods=['POST'])
def agregar_socio():
    """API para agregar nuevo socio - USA TUS CAMPOS"""
    if 'admin_logged_in' not in session:
        return jsonify({'success': False, 'message': 'No autorizado'}), 401
    
    try:
        datos = (
            request.form.get('nombre'),
            request.form.get('dni'),
            request.form.get('fecha_nacimiento'),
            request.form.get('telefono')
        )
        
        query = f'''
        INSERT INTO {TABLA_SOCIOS} (nombre, dni, fecha_nacimiento, telefono)
        VALUES (%s, %s, %s, %s)
        '''
        
        socio_id = execute_query(query, datos)
        
        if socio_id:
            return jsonify({
                'success': True,
                'message': '✅ Socio agregado exitosamente',
                'id': socio_id
            })
        else:
            return jsonify({
                'success': False,
                'message': '❌ Error al guardar socio'
            }), 500
            
    except Exception as e:
        return jsonify({
            'success': False,
            'message': f'❌ Error: {str(e)}'
        }), 500

@app.route('/admin/eliminar-socio/<int:id>', methods=['DELETE'])
def eliminar_socio(id):
    """API para eliminar socio"""
    if 'admin_logged_in' not in session:
        return jsonify({'success': False, 'message': 'No autorizado'}), 401
    
    try:
        resultado = execute_query(f"DELETE FROM {TABLA_SOCIOS} WHERE id = %s", (id,))
        
        if resultado is not None:
            return jsonify({
                'success': True,
                'message': '✅ Socio eliminado exitosamente'
            })
        else:
            return jsonify({
                'success': False,
                'message': '❌ Error al eliminar socio'
            }), 500
            
    except Exception as e:
        return jsonify({
            'success': False,
            'message': f'❌ Error: {str(e)}'
        }), 500

# ==================== CRUD ACTIVIDADES ====================
@app.route('/admin/agregar-actividad', methods=['POST'])
def agregar_actividad():
    """API para agregar actividad - USA TUS CAMPOS"""
    if 'admin_logged_in' not in session:
        return jsonify({'success': False, 'message': 'No autorizado'}), 401
    
    try:
        datos = (
            request.form.get('actividad_deporte'),
            request.form.get('dia'),
            request.form.get('horario'),
            request.form.get('periodo', ''),
            request.form.get('descripcion', ''),
            request.form.get('lugar', ''),
            int(request.form.get('capacidad', 20)),
            int(request.form.get('activo', 1))
        )
        
        query = f'''
        INSERT INTO {TABLA_ACTIVIDADES} 
        (actividad_deporte, dia, horario, periodo, descripcion, lugar, capacidad, activo)
        VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
        '''
        
        actividad_id = execute_query(query, datos)
        
        if actividad_id:
            return jsonify({
                'success': True,
                'message': '✅ Actividad agregada exitosamente',
                'id': actividad_id
            })
        else:
            return jsonify({
                'success': False,
                'message': '❌ Error al guardar actividad'
            }), 500
            
    except Exception as e:
        return jsonify({
            'success': False,
            'message': f'❌ Error: {str(e)}'
        }), 500

# ==================== RUTAS DE INFORMACIÓN ====================
@app.route('/actividades')
def actividades_publico():
    """Página pública de actividades"""
    actividades = execute_query(
        f"SELECT * FROM {TABLA_ACTIVIDADES} WHERE activo = 1 ORDER BY dia, horario",
        fetch_all=True
    ) or []
    return render_template('actividades.html', actividades=actividades, es_publico=True)

@app.route('/informacion')
def informacion():
    return render_template('information.html')

@app.route('/sobre-sistema')
def sobre_sistema():
    return render_template('sobre_sistema.html')

# ==================== MANEJO DE ERRORES ====================
@app.errorhandler(404)
def pagina_no_encontrada(error):
    return render_template('404.html'), 404

@app.errorhandler(500)
def error_servidor(error):
    return render_template('500.html'), 500

if __name__ == '__main__':
    print("=" * 60)
    print("🚀 SERVICIO INICIADO - CLUB BARRIAL")
    print("=" * 60)
    print(f"📊 Base de datos: {DB_CONFIG['database']}")
    print(f"📋 Tablas detectadas:")
    print(f"   👥 {TABLA_SOCIOS}")
    print(f"   📝 {TABLA_INSCRIPCIONES}")
    print(f"   ⚽ {TABLA_ACTIVIDADES}")
    print(f"   🔐 {TABLA_USUARIOS}")
    print("🌐 Acceso Público: http://localhost:5000/")
    print("🔐 Panel Admin:    http://localhost:5000/login")
    print("=" * 60)
    
    # Verificar conexión y tablas
    conn = get_db_connection()
    if conn:
        print("✅ Conexión a MySQL exitosa")
        
        # Verificar que existan las tablas
        cursor = conn.cursor()
        cursor.execute("SHOW TABLES")
        tablas = [tabla[0] for tabla in cursor.fetchall()]
        
        for tabla_necesaria in [TABLA_SOCIOS, TABLA_INSCRIPCIONES, TABLA_ACTIVIDADES, TABLA_USUARIOS]:
            if tabla_necesaria in tablas:
                print(f"   ✅ Tabla '{tabla_necesaria}' encontrada")
            else:
                print(f"   ❌ Tabla '{tabla_necesaria}' NO encontrada")
        
        cursor.close()
        conn.close()
    else:
        print("❌ Error: No se pudo conectar a MySQL")
    
    app.run(debug=True, host='0.0.0.0', port=5000)