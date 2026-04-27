from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
from typing import Optional
import random

app = FastAPI(title="RPG API", version="1.0")

db: dict = {}
id_counter = 1

class PersonajeBase(BaseModel):
    nombre: str
    color_piel: str
    raza: str
    fuerza: int = Field(ge=1, le=100)
    agilidad: int = Field(ge=1, le=100)
    magia: int = Field(ge=1, le=100)
    conocimiento: int = Field(ge=1, le=100)

class PersonajeUpdate(BaseModel):
    nombre: Optional[str] = None
    color_piel: Optional[str] = None
    raza: Optional[str] = None
    fuerza: Optional[int] = Field(default=None, ge=1, le=100)
    agilidad: Optional[int] = Field(default=None, ge=1, le=100)
    magia: Optional[int] = Field(default=None, ge=1, le=100)
    conocimiento: Optional[int] = Field(default=None, ge=1, le=100)

@app.post("/personajes", status_code=201)
def crear_personaje(p: PersonajeBase):
    global id_counter
    personaje = {"id": id_counter, **p.model_dump()}
    db[id_counter] = personaje
    id_counter += 1
    return personaje

@app.get("/personajes")
def listar_personajes():
    return list(db.values())

@app.get("/personajes/{id}")
def obtener_personaje(id: int):
    if id not in db:
        raise HTTPException(status_code=404, detail="Personaje no encontrado")
    return db[id]

@app.put("/personajes/{id}")
def actualizar_personaje(id: int, datos: PersonajeUpdate):
    if id not in db:
        raise HTTPException(status_code=404, detail="Personaje no encontrado")
    for campo, valor in datos.model_dump(exclude_none=True).items():
        db[id][campo] = valor
    return db[id]

@app.delete("/personajes/{id}")
def eliminar_personaje(id: int):
    if id not in db:
        raise HTTPException(status_code=404, detail="Personaje no encontrado")
    eliminado = db.pop(id)
    return {"mensaje": f"Personaje '{eliminado['nombre']}' eliminado"}

def calcular_poder(p: dict) -> float:
    base = (
        p["fuerza"] * 1.5 +
        p["agilidad"] * 1.2 +
        p["magia"] * 1.3 +
        p["conocimiento"] * 1.0
    )
    return round(base * random.uniform(0.90, 1.10), 2)

@app.post("/batalla")
def batallar(id1: int, id2: int):
    if id1 not in db:
        raise HTTPException(status_code=404, detail=f"Personaje {id1} no encontrado")
    if id2 not in db:
        raise HTTPException(status_code=404, detail=f"Personaje {id2} no encontrado")
    if id1 == id2:
        raise HTTPException(status_code=400, detail="Un personaje no puede batallar contra sí mismo")
    p1, p2 = db[id1], db[id2]
    poder1, poder2 = calcular_poder(p1), calcular_poder(p2)
    if poder1 > poder2:
        ganador, perdedor = p1["nombre"], p2["nombre"]
    elif poder2 > poder1:
        ganador, perdedor = p2["nombre"], p1["nombre"]
    else:
        ganador, perdedor = "Empate", None
    return {
        "resultado": {"ganador": ganador, "perdedor": perdedor},
        "puntajes": {p1["nombre"]: poder1, p2["nombre"]: poder2},
        "resumen": (
            f"{ganador} venció a {perdedor} con {max(poder1,poder2)} vs {min(poder1,poder2)}."
            if ganador != "Empate" else "La batalla terminó en empate."
        ),
        "detalle_combate": {
            p1["nombre"]: {"daño_fisico": round(p1["fuerza"]*1.5,2), "evasion": round(p1["agilidad"]*1.2,2), "ataque_magico": round(p1["magia"]*1.3,2), "bonus": p1["conocimiento"]},
            p2["nombre"]: {"daño_fisico": round(p2["fuerza"]*1.5,2), "evasion": round(p2["agilidad"]*1.2,2), "ataque_magico": round(p2["magia"]*1.3,2), "bonus": p2["conocimiento"]}
        }
    }
