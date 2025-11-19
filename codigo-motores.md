# Codigo motores
```C
import network
import socket
from machine import Pin, PWM
import time

SSID = "Familia_Salgado"
PASSWORD = "**24fabio@FJ"

MOTOR_A1 = Pin(2, Pin.OUT)
MOTOR_A2 = Pin(3, Pin.OUT)
PWM_A = PWM(Pin(6))
PWM_A.freq(1000)
PWM_A.duty_u16(0)

MOTOR_B1 = Pin(4, Pin.OUT)
MOTOR_B2 = Pin(5, Pin.OUT)
PWM_B = PWM(Pin(7))
PWM_B.freq(1000)
PWM_B.duty_u16(0)

motorA = False
motorB = False
speedA = 0
speedB = 0

def html_page():
    return f"""
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Control Wetlandcare</title>

<style>
body {{
  font-family: sans-serif;
  text-align: center;
  background: #111;
  color: white;
}}
button {{
  font-size: 20px;
  padding: 15px;
  margin: 10px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
}}
.on {{ background: #4CAF50; }}
.off {{ background: #f44336; }}
.slider {{
  width: 80%;
  margin: 20px;
}}
hr {{
  margin: 40px 0;
  border: 1px solid #333;
}}
</style>
</head>

<body>
<h2>Control del Wetlandcare</h2>

<!-- MOTOR A -->
<h3>Motor Izquierda</h3>
<button id="btnA" class="{ 'on' if motorA else 'off' }" onclick="toggle('A')">
  { 'Apagar' if motorA else 'Encender' }
</button>

<p>Velocidad: <span id="speedAVal">{speedA}</span>%</p>
<input type="range" min="0" max="100" value="{speedA}"
class="slider" oninput="setSpeed('A', this.value)">

<hr>

<!-- MOTOR B -->
<h3>Motor Derecha</h3>
<button id="btnB" class="{ 'on' if motorB else 'off' }" onclick="toggle('B')">
  { 'Apagar' if motorB else 'Encender' }
</button>

<p>Velocidad: <span id="speedBVal">{speedB}</span>%</p>
<input type="range" min="0" max="100" value="{speedB}"
class="slider" oninput="setSpeed('B', this.value)">

<script>
// -------- Toggle Motor ----------
function toggle(m) {
  fetch('/toggle' + m)
    .then(r => r.text())
    .then(state => {
      let btn = document.getElementById('btn' + m);
      if (state === "ON") {
        btn.className = "on";
        btn.innerText = "Apagar";
      } else {
        btn.className = "off";
        btn.innerText = "Encender";
      }
    });
}

// -------- Ajustar velocidad --------
function setSpeed(m, val) {
  fetch('/speed' + m + '?v=' + val);
  document.getElementById('speed' + m + 'Val').innerText = val;
}
</script>

</body>
</html>
"""

def toggle_motor_A():
    global motorA
    motorA = not motorA
    if motorA:
        MOTOR_A1.on()
        MOTOR_A2.off()
    else:
        MOTOR_A1.off()
        MOTOR_A2.off()
        PWM_A.duty_u16(0)
    return "ON" if motorA else "OFF"

def toggle_motor_B():
    global motorB
    motorB = not motorB
    if motorB:
        MOTOR_B1.on()
        MOTOR_B2.off()
    else:
        MOTOR_B1.off()
        MOTOR_B2.off()
        PWM_B.duty_u16(0)
    return "ON" if motorB else "OFF"

def set_speed_A(value):
    global speedA
    speedA = int(value)
    PWM_A.duty_u16(int(speedA * 655.35))

def set_speed_B(value):
    global speedB
    speedB = int(value)
    PWM_B.duty_u16(int(speedB * 655.35))

def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, PASSWORD)
    print("Conectando a WiFi", end="")
    while not wlan.isconnected():
        time.sleep(0.5)
        print(".", end="")

    print("\nWiFi conectado!")
    print("IP:", wlan.ifconfig()[0])
    return wlan.ifconfig()[0]

def start_server(ip):
    addr = socket.getaddrinfo(ip, 80)[0][-1]
    s = socket.socket()
    s.bind(addr)
    s.listen(5)
    print("Servidor en: http://{}".format(ip))

    while True:
        cl, addr = s.accept()
        request = cl.recv(1024).decode()

        if "GET /toggleA" in request:
            cl.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\n" +
                    toggle_motor_A())

        elif "GET /toggleB" in request:
            cl.send("HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\n" +
                    toggle_motor_B())

        elif "GET /speedA" in request:
            value = request.split("v=")[1]
            set_speed_A(value)
            cl.send("HTTP/1.1 200 OK\r\n\r\n")

        elif "GET /speedB" in request:
            value = request.split("v=")[1]
            set_speed_B(value)
            cl.send("HTTP/1.1 200 OK\r\n\r\n")

        else:
            cl.send("HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n" +
                    html_page())

        cl.close()
        
ip = connect_wifi()
start_server(ip)

```