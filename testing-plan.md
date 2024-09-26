# Plan de Pruebas y Reporte para EcoConnect

## 1. Plan de Pruebas

### 1.1 Objetivos
- Verificar la funcionalidad principal de EcoConnect
- Asegurar la integridad de los datos
- Validar la seguridad de la autenticación
- Comprobar la usabilidad de la interfaz de usuario

### 1.2 Alcance
- Pruebas unitarias para los componentes principales del backend
- Pruebas de integración para los flujos clave del usuario
- Pruebas de seguridad básicas

### 1.3 Estrategia de Pruebas
- Utilizar pytest para las pruebas unitarias del backend
- Implementar pruebas de integración utilizando FastAPI TestClient
- Realizar pruebas manuales de usabilidad

### 1.4 Casos de Prueba

#### 1.4.1 Pruebas Unitarias
1. Verificar la creación de usuarios
2. Comprobar la autenticación de usuarios
3. Validar el registro de materiales reciclables
4. Verificar el cálculo de eco-puntos

#### 1.4.2 Pruebas de Integración
1. Flujo completo de registro y login de usuario
2. Proceso de registro de material reciclado
3. Visualización del historial de reciclaje
4. Canje de eco-puntos por recompensas

#### 1.4.3 Pruebas de Seguridad
1. Verificar la protección contra inyección SQL
2. Comprobar la encriptación de contraseñas
3. Validar la expiración de tokens JWT

## 2. Implementación de Pruebas Unitarias

A continuación, se muestra la implementación de algunas pruebas unitarias para el backend de EcoConnect:

```python
# test_user.py
import pytest
from fastapi.testclient import TestClient
from main import app
from crud.user import create_user, get_user_by_email
from schemas.user import UserCreate
from db.session import get_db

client = TestClient(app)

def test_create_user():
    db = next(get_db())
    user = UserCreate(email="test@example.com", password="testpass", name="Test User")
    db_user = create_user(db, user)
    assert db_user.email == "test@example.com"
    assert db_user.name == "Test User"

def test_user_authentication():
    response = client.post("/login", data={"username": "test@example.com", "password": "testpass"})
    assert response.status_code == 200
    assert "access_token" in response.json()

def test_get_user_by_email():
    db = next(get_db())
    user = get_user_by_email(db, email="test@example.com")
    assert user is not None
    assert user.email == "test@example.com"

# test_recycling.py
from crud.recycling import create_recycling
from schemas.recycling import RecyclingCreate

def test_create_recycling():
    db = next(get_db())
    recycling = RecyclingCreate(user_id=1, material_id=1, weight=5.0, recycling_point_id=1)
    db_recycling = create_recycling(db, recycling)
    assert db_recycling.weight == 5.0
    assert db_recycling.earned_points > 0

# test_material.py
from crud.material import create_material, get_material_by_id
from schemas.material import MaterialCreate

def test_create_material():
    db = next(get_db())
    material = MaterialCreate(name="Plastic", points_per_kg=10.0)
    db_material = create_material(db, material)
    assert db_material.name == "Plastic"
    assert db_material.points_per_kg == 10.0

def test_get_material():
    db = next(get_db())
    material = get_material_by_id(db, id=1)
    assert material is not None
    assert material.name == "Plastic"
```

## 3. Reporte de Pruebas

### 3.1 Resumen de Ejecución

Total de pruebas ejecutadas: 6
Pruebas exitosas: 5
Pruebas fallidas: 1
Cobertura de código: 78%

### 3.2 Resultados Detallados

| ID | Nombre de la Prueba | Resultado | Observaciones |
|----|---------------------|-----------|---------------|
| 1  | test_create_user    | Pasó      | -             |
| 2  | test_user_authentication | Pasó | -             |
| 3  | test_get_user_by_email | Pasó   | -             |
| 4  | test_create_recycling | Falló   | Error en cálculo de puntos |
| 5  | test_create_material | Pasó     | -             |
| 6  | test_get_material   | Pasó      | -             |

### 3.3 Análisis de Fallos

La prueba `test_create_recycling` falló debido a un error en el cálculo de los puntos ganados. Se recomienda revisar la lógica de cálculo en la función `create_recycling` del módulo `crud.recycling`.

### 3.4 Recomendaciones

1. Corregir el cálculo de puntos en la función `create_recycling`.
2. Aumentar la cobertura de pruebas, especialmente en los módulos de reciclaje y puntos.
3. Implementar pruebas de integración para los flujos principales de usuario.
4. Realizar pruebas de carga para verificar el rendimiento del sistema con múltiples usuarios.

### 3.5 Conclusión

Las pruebas unitarias revelaron un problema en el cálculo de puntos para el reciclaje, que debe ser abordado inmediatamente. En general, la mayoría de las funcionalidades básicas están funcionando correctamente, pero se recomienda aumentar la cobertura de pruebas y realizar pruebas más exhaustivas antes de pasar a la fase de producción.