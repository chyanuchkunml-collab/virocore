import socket

try:
    socket.create_connection(("8.8.8.8", 53), timeout=3)
except OSError:
    print("ไม่สามารถเชื่อมต่ออินเทอร์เน็ตได้")
