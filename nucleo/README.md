Núcleo
Aquí va el código del servidor, la transcripción y el detector de estafas.
Daniel
Karla
Esperanza
Mildreth

Servidor WebSocket base FastAPI: recibe texto y devuelve una respuesta.


from fastapi import FastAPI, WebSocket
import uvicorn

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):

    await websocket.accept()

    print("Cliente conectado")

    while True:

        data = await websocket.receive_text()

        print(f"Mensaje que se ha recibido: {data}")

        respuesta = f"Servidor interno de Python recibió: {data}"

        await websocket.send_text(respuesta)

if __name__ == "__main__":

    uvicorn.run(
        app,
        host="0.0.0.0",
        port=8000
    )
