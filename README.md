# Barber_el_Pelon ya con la interfaz
# =============================================================================
# BARBERIA EL PELON - SISTEMA DE CAJA
# Interfaz grafica con Tkinter (incluido en Python).
# Ejecutar: python barberia_el_pelon.py
# =============================================================================

import tkinter as tk
from tkinter import ttk, messagebox, simpledialog
from datetime import datetime
from pathlib import Path

# -----------------------------------------------------------------------------
# 1. CATALOGOS Y DATOS (se conserva la esencia del backend original)
# -----------------------------------------------------------------------------

servicios = {
    1: ("Corte de Cabello Tradicional", 200.00),
    2: ("Arreglo / Delineado de Barba", 150.00),
    3: ("Combo Imperial (Corte + Barba)", 300.00),
    4: ("Tinte / Camuflaje de Canas", 400.00),
    5: ("Limpieza Facial y Mascarilla", 180.00),
}

productos = {
    "Cera": 120.00,
    "Minoxidil": 350.00,
    "Gel": 80.00,
    "Espuma de afeitar": 110.00,
    "Shampoo": 160.00,
}

barberos = [
    {"nombre": "Josué", "experiencia": ""},
    {"nombre": "John", "experiencia": ""},
    {"nombre": "Alfredo", "experiencia": ""},
]


def gestionarSeleccion(opcion, seleccion):
    """Mantiene las reglas originales de sustitucion y unificacion."""
    seleccion = list(seleccion)

    if opcion in (1, 2):
        if 3 in seleccion:
            seleccion.remove(3)
        if opcion not in seleccion:
            seleccion.append(opcion)
    elif opcion == 3:
        seleccion = [s for s in seleccion if s not in (1, 2)]
        if 3 not in seleccion:
            seleccion.append(3)
    elif opcion in (4, 5):
        if opcion not in seleccion:
            seleccion.append(opcion)

    if 1 in seleccion and 2 in seleccion:
        seleccion.remove(1)
        seleccion.remove(2)
        seleccion.append(3)

    return seleccion


# -----------------------------------------------------------------------------
# 2. APLICACION
# -----------------------------------------------------------------------------

class BarberiaApp:
    def __init__(self, root):
        self.root = root
        self.root.title("BARBERIA EL PELON | Punto de venta")
        self.root.geometry("1380x820")
        self.root.minsize(1120, 700)
        self.root.configure(bg="#151719")

        self.color_fondo = "#151719"
        self.color_panel = "#202427"
        self.color_panel2 = "#292f33"
        self.color_rojo = "#b52832"
        self.color_rojo_hover = "#d13a45"
        self.color_texto = "#f4f4f4"
        self.color_secundario = "#aeb6ba"
        self.color_verde = "#23845b"

        self.servicios_elegidos = []
        self.productos_elegidos = {}  # nombre: cantidad
        self.cliente = ""
        self.peluquero = ""
        self.descuento = 0.0
        self.compro_membresia = False
        self.propina = 0.0
        self.total_pagar = 0.0
        self.usuario = "barbero123"
        self.contrasena = "secret123"

        self.configurar_estilos()
        self.mostrar_login()

    # -------------------------------------------------------------------------
    # Estilos y utilidades
    # -------------------------------------------------------------------------

    def configurar_estilos(self):
        style = ttk.Style()
        style.theme_use("clam")
        style.configure(
            "Treeview",
            background=self.color_panel2,
            foreground=self.color_texto,
            fieldbackground=self.color_panel2,
            rowheight=29,
            borderwidth=0,
            font=("Segoe UI", 10),
        )
        style.configure(
            "Treeview.Heading",
            background="#343b40",
            foreground="white",
            font=("Segoe UI", 10, "bold"),
            relief="flat",
        )
        style.map("Treeview", background=[("selected", self.color_rojo)])
        style.configure(
            "TCombobox",
            fieldbackground=self.color_panel2,
            background=self.color_panel2,
            foreground="white",
            arrowcolor="white",
        )

    def limpiar(self):
        for widget in self.root.winfo_children():
            widget.destroy()

    def etiqueta(self, parent, texto, size=10, color=None, bold=False, **kwargs):
        return tk.Label(
            parent,
            text=texto,
            bg=kwargs.pop("bg", self.color_panel),
            fg=color or self.color_texto,
            font=("Segoe UI", size, "bold" if bold else "normal"),
            **kwargs,
        )

    def boton(self, parent, texto, comando, color=None, width=None):
        return tk.Button(
            parent,
            text=texto,
            command=comando,
            bg=color or self.color_rojo,
            fg="white",
            activebackground=self.color_rojo_hover,
            activeforeground="white",
            relief="flat",
            bd=0,
            cursor="hand2",
            font=("Segoe UI", 10, "bold"),
            padx=12,
            pady=9,
            width=width,
        )

    def entrada(self, parent, variable=None, show=None, width=24):
        return tk.Entry(
            parent,
            textvariable=variable,
            show=show,
            width=width,
            bg=self.color_panel2,
            fg="white",
            insertbackground="white",
            relief="flat",
            font=("Segoe UI", 11),
        )

    # -------------------------------------------------------------------------
    # Inicio de sesion
    # -------------------------------------------------------------------------

    def mostrar_login(self):
        self.limpiar()
        contenedor = tk.Frame(self.root, bg=self.color_fondo)
        contenedor.pack(expand=True)

        tk.Frame(contenedor, bg=self.color_rojo, height=7, width=430).pack(fill="x")
        self.etiqueta(
            contenedor, "EL PELON", 28, bold=True, bg=self.color_fondo
        ).pack(pady=(28, 3))
        self.etiqueta(
            contenedor, "SISTEMA DE PUNTO DE VENTA", 11,
            color=self.color_secundario, bg=self.color_fondo
        ).pack(pady=(0, 25))

        tarjeta = tk.Frame(contenedor, bg=self.color_panel, padx=35, pady=28)
        tarjeta.pack()

        self.etiqueta(tarjeta, "INICIAR SESION", 15, bold=True).pack(anchor="w", pady=(0, 18))
        self.etiqueta(tarjeta, "Usuario", color=self.color_secundario).pack(anchor="w")
        self.login_usuario = self.entrada(tarjeta, width=34)
        self.login_usuario.pack(pady=(5, 15), ipady=8)

        self.etiqueta(tarjeta, "Contrasena", color=self.color_secundario).pack(anchor="w")
        self.login_password = self.entrada(tarjeta, show="*", width=34)
        self.login_password.pack(pady=(5, 20), ipady=8)

        self.boton(tarjeta, "ENTRAR AL SISTEMA", self.validar_login, width=31).pack(fill="x")
        self.login_password.bind("<Return>", lambda _e: self.validar_login())

        self.etiqueta(
            contenedor, "Barberia El Pelon  |  Caja y administracion",
            9, color="#747d82", bg=self.color_fondo
        ).pack(pady=22)

    def validar_login(self):
        if (self.login_usuario.get().strip() == self.usuario and
                self.login_password.get().strip() == self.contrasena):
            self.mostrar_caja()
        else:
            messagebox.showerror("Acceso denegado", "Usuario o contrasena incorrectos.")

    # -------------------------------------------------------------------------
    # Pantalla principal de caja
    # -------------------------------------------------------------------------

    def mostrar_caja(self):
        self.limpiar()

        encabezado = tk.Frame(self.root, bg="#101214", padx=20, pady=13)
        encabezado.pack(fill="x")
        tk.Label(
            encabezado, text="EL PELON", bg="#101214", fg="white",
            font=("Segoe UI", 21, "bold")
        ).pack(side="left")
        tk.Label(
            encabezado, text="  |  PUNTO DE VENTA", bg="#101214",
            fg=self.color_secundario, font=("Segoe UI", 10, "bold")
        ).pack(side="left", pady=(7, 0))
        tk.Label(
            encabezado, text=datetime.now().strftime("%d/%m/%Y"),
            bg="#101214", fg=self.color_secundario, font=("Segoe UI", 10)
        ).pack(side="right", pady=8)

        barra = tk.Frame(self.root, bg=self.color_panel, padx=15, pady=10)
        barra.pack(fill="x")
        self.etiqueta(barra, "CLIENTE", 9, color=self.color_secundario).pack(side="left")
        self.var_cliente = tk.StringVar(value=self.cliente)
        self.entrada(barra, self.var_cliente, width=25).pack(side="left", padx=(8, 22), ipady=6)

        self.etiqueta(barra, "BARBERO", 9, color=self.color_secundario).pack(side="left")
        nombres = [b["nombre"] for b in barberos]
        self.var_barbero = tk.StringVar(value=self.peluquero or (nombres[0] if nombres else ""))
        self.combo_barbero = ttk.Combobox(
            barra, textvariable=self.var_barbero, values=nombres, width=22, state="normal"
        )
        self.combo_barbero.pack(side="left", padx=8, ipady=5)
        self.boton(barra, "Gestionar barberos", self.gestionar_barberos, "#424b51").pack(side="right")

        cuerpo = tk.Frame(self.root, bg=self.color_fondo, padx=14, pady=14)
        cuerpo.pack(fill="both", expand=True)

        # Columna de catalogos
        izquierda = tk.Frame(cuerpo, bg=self.color_panel, padx=13, pady=13)
        izquierda.pack(side="left", fill="both", expand=True, padx=(0, 10))

        self.etiqueta(izquierda, "CATALOGO DE SERVICIOS", 12, bold=True).pack(anchor="w")
        self.etiqueta(
            izquierda, "Selecciona un servicio para agregarlo a la cuenta",
            9, color=self.color_secundario
        ).pack(anchor="w", pady=(2, 9))

        for sid, (nombre, precio) in servicios.items():
            fila = tk.Frame(izquierda, bg=self.color_panel2, padx=9, pady=7)
            fila.pack(fill="x", pady=3)
            tk.Label(
                fila, text=nombre, bg=self.color_panel2, fg="white",
                font=("Segoe UI", 9), anchor="w"
            ).pack(side="left", fill="x", expand=True)
            tk.Label(
                fila, text=f"${precio:,.2f}", bg=self.color_panel2,
                fg="#f0c4c6", font=("Segoe UI", 9, "bold")
            ).pack(side="left", padx=8)
            self.boton(
                fila, "AGREGAR", lambda x=sid: self.agregar_servicio(x),
                width=9
            ).pack(side="right")

        tk.Frame(izquierda, bg="#41494e", height=1).pack(fill="x", pady=13)
        self.etiqueta(izquierda, "PRODUCTOS", 12, bold=True).pack(anchor="w")
        self.etiqueta(
            izquierda, "Agrega unidades al carrito",
            9, color=self.color_secundario
        ).pack(anchor="w", pady=(2, 8))

        self.lista_productos_ui = tk.Listbox(
            izquierda, bg=self.color_panel2, fg="white",
            selectbackground=self.color_rojo, relief="flat",
            font=("Segoe UI", 10), height=7
        )
        self.lista_productos_ui.pack(fill="x")
        self.actualizar_lista_productos()

        acciones_productos = tk.Frame(izquierda, bg=self.color_panel)
        acciones_productos.pack(fill="x", pady=8)
        self.boton(
            acciones_productos, "Agregar seleccionado", self.agregar_producto,
            color=self.color_verde
        ).pack(side="left", fill="x", expand=True, padx=(0, 4))
        self.boton(
            acciones_productos, "Administrar catalogo", self.gestionar_productos,
            color="#424b51"
        ).pack(side="left", fill="x", expand=True, padx=(4, 0))

        # Columna central: ticket
        centro = tk.Frame(cuerpo, bg=self.color_panel, padx=13, pady=13)
        centro.pack(side="left", fill="both", expand=True, padx=5)
        self.etiqueta(centro, "DETALLE DE LA CUENTA", 12, bold=True).pack(anchor="w")
        self.etiqueta(
            centro, "Servicios y productos seleccionados",
            9, color=self.color_secundario
        ).pack(anchor="w", pady=(2, 10))

        columnas = ("tipo", "concepto", "cantidad", "importe")
        self.tabla = ttk.Treeview(centro, columns=columnas, show="headings", height=17)
        for col, titulo in zip(columnas, ("TIPO", "CONCEPTO", "CANT.", "IMPORTE")):
            self.tabla.heading(col, text=titulo)
        self.tabla.column("tipo", width=78, anchor="center")
        self.tabla.column("concepto", width=205)
        self.tabla.column("cantidad", width=58, anchor="center")
        self.tabla.column("importe", width=95, anchor="e")
        self.tabla.pack(fill="both", expand=True)

        controles = tk.Frame(centro, bg=self.color_panel)
        controles.pack(fill="x", pady=(10, 0))
        self.boton(controles, "Quitar elemento", self.quitar_elemento, "#424b51").pack(side="left")
        self.boton(controles, "Vaciar cuenta", self.vaciar_cuenta, "#71343a").pack(side="right")

        # Columna derecha: totales y cobro
        derecha = tk.Frame(cuerpo, bg=self.color_panel, padx=15, pady=15, width=270)
        derecha.pack(side="right", fill="y", padx=(10, 0))
        derecha.pack_propagate(False)

        self.etiqueta(derecha, "RESUMEN DE VENTA", 12, bold=True).pack(anchor="w", pady=(0, 15))
        self.var_servicios = tk.StringVar(value="$0.00")
        self.var_productos = tk.StringVar(value="$0.00")
        self.var_subtotal = tk.StringVar(value="$0.00")
        self.var_descuento = tk.StringVar(value="$0.00")
        self.var_total = tk.StringVar(value="$0.00")

        self.fila_total(derecha, "Servicios", self.var_servicios)
        self.fila_total(derecha, "Productos", self.var_productos)
        self.fila_total(derecha, "Subtotal", self.var_subtotal)
        self.fila_total(derecha, "Descuento VIP", self.var_descuento, color="#72c99d")

        tk.Frame(derecha, bg="#454d52", height=1).pack(fill="x", pady=13)
        self.etiqueta(derecha, "TOTAL A PAGAR", 10, color=self.color_secundario).pack(anchor="w")
        tk.Label(
            derecha, textvariable=self.var_total, bg=self.color_panel,
            fg="#ffffff", font=("Segoe UI", 25, "bold")
        ).pack(anchor="w", pady=(2, 17))

        self.var_membresia = tk.BooleanVar(value=False)
        tk.Checkbutton(
            derecha, text="Aplicar membresia VIP (15%)",
            variable=self.var_membresia, command=self.actualizar_totales,
            bg=self.color_panel, fg="white", selectcolor=self.color_panel2,
            activebackground=self.color_panel, activeforeground="white",
            font=("Segoe UI", 9), wraplength=230
        ).pack(anchor="w", pady=(0, 6))
        self.boton(derecha, "Vender membresia por $500", self.comprar_membresia, "#424b51").pack(fill="x", pady=(0, 12))

        self.etiqueta(derecha, "Propina (opcional)", 9, color=self.color_secundario).pack(anchor="w")
        self.var_propina = tk.StringVar(value="0")
        self.entrada(derecha, self.var_propina, width=20).pack(fill="x", pady=(5, 14), ipady=6)

        self.boton(derecha, "COBRAR / FINALIZAR", self.abrir_pago, color=self.color_verde).pack(fill="x", pady=(3, 8))
        self.boton(derecha, "Nueva venta", self.nueva_venta, color="#424b51").pack(fill="x")

        self.actualizar_ticket()
        self.actualizar_totales()

    def fila_total(self, parent, titulo, variable, color=None):
        fila = tk.Frame(parent, bg=self.color_panel)
        fila.pack(fill="x", pady=5)
        tk.Label(
            fila, text=titulo, bg=self.color_panel,
            fg=color or self.color_secundario, font=("Segoe UI", 10)
        ).pack(side="left")
        tk.Label(
            fila, textvariable=variable, bg=self.color_panel,
            fg=color or "white", font=("Segoe UI", 10, "bold")
        ).pack(side="right")

    # -------------------------------------------------------------------------
    # Operaciones de la cuenta
    # -------------------------------------------------------------------------

    def agregar_servicio(self, sid):
        self.servicios_elegidos = gestionarSeleccion(sid, self.servicios_elegidos)
        self.actualizar_ticket()
        self.actualizar_totales()

    def actualizar_lista_productos(self):
        self.lista_productos_ui.delete(0, tk.END)
        for nombre, precio in productos.items():
            self.lista_productos_ui.insert(tk.END, f"{nombre}  |  ${precio:,.2f}")

    def agregar_producto(self):
        seleccion = self.lista_productos_ui.curselection()
        if not seleccion:
            messagebox.showwarning("Productos", "Selecciona un producto del catalogo.")
            return
        nombre = list(productos.keys())[seleccion[0]]
        self.productos_elegidos[nombre] = self.productos_elegidos.get(nombre, 0) + 1
        self.actualizar_ticket()
        self.actualizar_totales()

    def actualizar_ticket(self):
        if not hasattr(self, "tabla"):
            return
        for item in self.tabla.get_children():
            self.tabla.delete(item)

        for sid in self.servicios_elegidos:
            nombre, precio = servicios[sid]
            self.tabla.insert("", "end", values=("Servicio", nombre, 1, f"${precio:,.2f}"),
                              tags=(f"servicio_{sid}",))
        for nombre, cantidad in self.productos_elegidos.items():
            importe = productos[nombre] * cantidad
            self.tabla.insert("", "end", values=("Producto", nombre, cantidad, f"${importe:,.2f}"),
                              tags=(f"producto_{nombre}",))

    def calcular_subtotales(self):
        total_servicios = sum(servicios[sid][1] for sid in self.servicios_elegidos)
        total_productos = sum(productos[n] * c for n, c in self.productos_elegidos.items())
        return total_servicios, total_productos

    def actualizar_totales(self):
        if not hasattr(self, "var_total"):
            return
        ts, tp = self.calcular_subtotales()
        subtotal = ts + tp
        descuento = subtotal * 0.15 if self.var_membresia.get() else 0
        total = subtotal - descuento + (500 if self.compro_membresia else 0)
        self.var_servicios.set(f"${ts:,.2f}")
        self.var_productos.set(f"${tp:,.2f}")
        self.var_subtotal.set(f"${subtotal:,.2f}")
        self.var_descuento.set(f"-${descuento:,.2f}")
        self.var_total.set(f"${total:,.2f}")

    def quitar_elemento(self):
        seleccionado = self.tabla.selection()
        if not seleccionado:
            messagebox.showinfo("Cuenta", "Selecciona un elemento del ticket para quitarlo.")
            return
        valores = self.tabla.item(seleccionado[0], "values")
        tipo, concepto = valores[0], valores[1]

        if tipo == "Servicio":
            sid = next((k for k, v in servicios.items() if v[0] == concepto), None)
            if sid in self.servicios_elegidos:
                self.servicios_elegidos.remove(sid)
        else:
            if concepto in self.productos_elegidos:
                self.productos_elegidos[concepto] -= 1
                if self.productos_elegidos[concepto] <= 0:
                    del self.productos_elegidos[concepto]

        self.actualizar_ticket()
        self.actualizar_totales()

    def vaciar_cuenta(self):
        if messagebox.askyesno("Vaciar cuenta", "Se quitaran todos los servicios y productos. Continuar?"):
            self.servicios_elegidos.clear()
            self.productos_elegidos.clear()
            self.compro_membresia = False
            self.var_membresia.set(False)
            self.actualizar_ticket()
            self.actualizar_totales()

    def nueva_venta(self):
        if not messagebox.askyesno("Nueva venta", "Iniciar una cuenta nueva?"):
            return
        self.servicios_elegidos.clear()
        self.productos_elegidos.clear()
        self.compro_membresia = False
        self.var_membresia.set(False)
        self.var_propina.set("0")
        self.var_cliente.set("")
        self.actualizar_ticket()
        self.actualizar_totales()

    # -------------------------------------------------------------------------
    # Administracion de productos y barberos
    # -------------------------------------------------------------------------

    def gestionar_productos(self):
        ventana = tk.Toplevel(self.root)
        ventana.title("Administrar productos")
        ventana.configure(bg=self.color_panel)
        ventana.geometry("470x440")
        ventana.transient(self.root)
        ventana.grab_set()

        self.etiqueta(ventana, "ADMINISTRAR CATALOGO", 14).pack(pady=14)
        lista = tk.Listbox(ventana, bg=self.color_panel2, fg="white",
                           selectbackground=self.color_rojo, relief="flat", height=11)
        lista.pack(fill="both", expand=True, padx=18)
        def refrescar():
            lista.delete(0, tk.END)
            for n, p in productos.items():
                lista.insert(tk.END, f"{n}  |  ${p:,.2f}")
            self.actualizar_lista_productos()
        refrescar()

        def agregar():
            nombre = simpledialog.askstring("Nuevo producto", "Nombre:", parent=ventana)
            if not nombre or not nombre.strip():
                return
            nombre = nombre.strip()
            if any(n.lower() == nombre.lower() for n in productos):
                messagebox.showerror("Catalogo", "Ese producto ya existe.", parent=ventana)
                return
            precio = simpledialog.askfloat("Precio", "Precio del producto:", minvalue=0.01, parent=ventana)
            if precio is None:
                return
            productos[nombre] = precio
            refrescar()
            self.actualizar_totales()

        def editar():
            idx = lista.curselection()
            if not idx:
                messagebox.showwarning("Catalogo", "Selecciona un producto.", parent=ventana)
                return
            viejo = list(productos.keys())[idx[0]]
            opciones = messagebox.askyesnocancel(
                "Editar producto",
                "Si: cambiar nombre\nNo: cambiar precio\nCancelar: volver",
                parent=ventana
            )
            if opciones is None:
                return
            if opciones:
                nuevo = simpledialog.askstring("Renombrar", "Nuevo nombre:", initialvalue=viejo, parent=ventana)
                if not nuevo or not nuevo.strip():
                    return
                nuevo = nuevo.strip()
                if any(n.lower() == nuevo.lower() and n != viejo for n in productos):
                    messagebox.showerror("Catalogo", "Ya existe ese nombre.", parent=ventana)
                    return
                productos[nuevo] = productos.pop(viejo)
                if viejo in self.productos_elegidos:
                    self.productos_elegidos[nuevo] = self.productos_elegidos.pop(viejo)
            else:
                precio = simpledialog.askfloat("Nuevo precio", "Precio:", initialvalue=productos[viejo],
                                               minvalue=0.01, parent=ventana)
                if precio is None:
                    return
                productos[viejo] = precio
            refrescar()
            self.actualizar_ticket()
            self.actualizar_totales()

        def eliminar():
            idx = lista.curselection()
            if not idx:
                messagebox.showwarning("Catalogo", "Selecciona un producto.", parent=ventana)
                return
            nombre = list(productos.keys())[idx[0]]
            if messagebox.askyesno("Eliminar", f"Eliminar {nombre} del catalogo?", parent=ventana):
                del productos[nombre]
                self.productos_elegidos.pop(nombre, None)
                refrescar()
                self.actualizar_ticket()
                self.actualizar_totales()

        botones = tk.Frame(ventana, bg=self.color_panel)
        botones.pack(fill="x", padx=18, pady=15)
        self.boton(botones, "Agregar", agregar, self.color_verde).pack(side="left", expand=True, fill="x", padx=3)
        self.boton(botones, "Editar", editar, "#424b51").pack(side="left", expand=True, fill="x", padx=3)
        self.boton(botones, "Eliminar", eliminar, "#71343a").pack(side="left", expand=True, fill="x", padx=3)

    def gestionar_barberos(self):
        ventana = tk.Toplevel(self.root)
        ventana.title("Administrar barberos")
        ventana.configure(bg=self.color_panel)
        ventana.geometry("450x420")
        ventana.transient(self.root)
        ventana.grab_set()

        self.etiqueta(ventana, "EQUIPO DE BARBEROS", 14).pack(pady=14)
        lista = tk.Listbox(ventana, bg=self.color_panel2, fg="white",
                           selectbackground=self.color_rojo, relief="flat", height=10)
        lista.pack(fill="both", expand=True, padx=18)

        def refrescar():
            lista.delete(0, tk.END)
            for b in barberos:
                extra = f" ({b['experiencia']})" if b["experiencia"] else ""
                lista.insert(tk.END, b["nombre"] + extra)
            self.combo_barbero["values"] = [b["nombre"] for b in barberos]
        refrescar()

        def agregar():
            nombre = simpledialog.askstring("Nuevo barbero", "Nombre completo:", parent=ventana)
            if not nombre or not nombre.strip():
                return
            nombre = nombre.strip()
            if any(b["nombre"].lower() == nombre.lower() for b in barberos):
                messagebox.showerror("Barberos", "Ese barbero ya existe.", parent=ventana)
                return
            exp = simpledialog.askstring("Experiencia", "Experiencia (opcional):", parent=ventana) or ""
            barberos.append({"nombre": nombre, "experiencia": exp.strip()})
            refrescar()

        def editar():
            idx = lista.curselection()
            if not idx:
                messagebox.showwarning("Barberos", "Selecciona un barbero.", parent=ventana)
                return
            b = barberos[idx[0]]
            nuevo = simpledialog.askstring("Editar nombre", "Nombre:", initialvalue=b["nombre"], parent=ventana)
            if nuevo and nuevo.strip():
                b["nombre"] = nuevo.strip()
            exp = simpledialog.askstring("Experiencia", "Experiencia:", initialvalue=b["experiencia"], parent=ventana)
            if exp is not None:
                b["experiencia"] = exp.strip()
            refrescar()
            if self.var_barbero.get() == b["nombre"]:
                self.var_barbero.set(b["nombre"])

        def eliminar():
            idx = lista.curselection()
            if not idx:
                messagebox.showwarning("Barberos", "Selecciona un barbero.", parent=ventana)
                return
            b = barberos[idx[0]]
            if messagebox.askyesno("Eliminar", f"Eliminar a {b['nombre']}?", parent=ventana):
                barberos.remove(b)
                refrescar()
                if self.var_barbero.get() == b["nombre"]:
                    self.var_barbero.set(barberos[0]["nombre"] if barberos else "")

        botones = tk.Frame(ventana, bg=self.color_panel)
        botones.pack(fill="x", padx=18, pady=15)
        self.boton(botones, "Agregar", agregar, self.color_verde).pack(side="left", expand=True, fill="x", padx=3)
        self.boton(botones, "Editar", editar, "#424b51").pack(side="left", expand=True, fill="x", padx=3)
        self.boton(botones, "Eliminar", eliminar, "#71343a").pack(side="left", expand=True, fill="x", padx=3)

    # -------------------------------------------------------------------------
    # Membresia, pago y ticket
    # -------------------------------------------------------------------------

    def comprar_membresia(self):
        if self.compro_membresia:
            messagebox.showinfo("Membresia", "La membresia ya esta agregada a esta venta.")
            return
        if messagebox.askyesno("Membresia VIP", "Agregar membresia VIP por $500?\nIncluye 15% de descuento."):
            self.compro_membresia = True
            self.var_membresia.set(True)
            self.actualizar_totales()

    def abrir_pago(self):
        cliente = self.var_cliente.get().strip()
        barbero = self.var_barbero.get().strip()
        if not cliente:
            messagebox.showwarning("Datos incompletos", "Ingresa el nombre del cliente.")
            return
        if not barbero:
            messagebox.showwarning("Datos incompletos", "Selecciona o escribe el nombre del barbero.")
            return

        ts, tp = self.calcular_subtotales()
        subtotal = ts + tp
        if subtotal == 0 and not self.compro_membresia:
            messagebox.showwarning("Cuenta vacia", "Agrega al menos un servicio o producto.")
            return

        try:
            propina = float(self.var_propina.get() or 0)
            if propina < 0:
                raise ValueError
        except ValueError:
            messagebox.showerror("Propina", "Ingresa una propina valida (cero o mayor).")
            return

        descuento = subtotal * 0.15 if self.var_membresia.get() else 0.0
        total = subtotal - descuento + (500 if self.compro_membresia else 0) + propina
        self.cliente = cliente
        self.peluquero = barbero
        self.descuento = descuento
        self.propina = propina
        self.total_pagar = total
        self.ventana_pago(total)

    def ventana_pago(self, total):
        ventana = tk.Toplevel(self.root)
        ventana.title("Procesar pago")
        ventana.configure(bg=self.color_panel)
        ventana.geometry("430x470")
        ventana.resizable(False, False)
        ventana.transient(self.root)
        ventana.grab_set()

        self.etiqueta(ventana, "FINALIZAR VENTA", 17).pack(pady=(22, 5))
        self.etiqueta(ventana, "Total a cobrar", 10, color=self.color_secundario).pack()
        tk.Label(
            ventana, text=f"${total:,.2f}", bg=self.color_panel,
            fg="white", font=("Segoe UI", 29, "bold")
        ).pack(pady=(0, 18))

        metodo = tk.StringVar(value="Efectivo")
        marco = tk.Frame(ventana, bg=self.color_panel)
        marco.pack(fill="x", padx=28)
        self.etiqueta(marco, "Metodo de pago", 10).pack(anchor="w")
        selector = ttk.Combobox(marco, textvariable=metodo, values=["Efectivo", "Tarjeta"], state="readonly")
        selector.pack(fill="x", pady=7, ipady=5)

        self.etiqueta(marco, "Monto recibido", 10).pack(anchor="w", pady=(12, 0))
        recibido = tk.StringVar(value=f"{total:.2f}")
        campo = self.entrada(marco, recibido, width=30)
        campo.pack(fill="x", pady=7, ipady=7)

        cambio_var = tk.StringVar(value="$0.00")
        self.etiqueta(marco, "Cambio", 9, color=self.color_secundario).pack(anchor="w", pady=(8, 0))
        tk.Label(
            marco, textvariable=cambio_var, bg=self.color_panel,
            fg="#75d4a3", font=("Segoe UI", 18, "bold")
        ).pack(anchor="w")

        def actualizar_cambio(*_):
            if metodo.get() == "Tarjeta":
                recibido.set(f"{total:.2f}")
                campo.configure(state="disabled")
                cambio_var.set("$0.00")
                return
            campo.configure(state="normal")
            try:
                cantidad = float(recibido.get())
                cambio_var.set(f"${max(0, cantidad-total):,.2f}")
            except ValueError:
                cambio_var.set("$0.00")

        metodo.trace_add("write", actualizar_cambio)
        recibido.trace_add("write", actualizar_cambio)
        actualizar_cambio()

        def confirmar_pago():
            if metodo.get() == "Tarjeta":
                monto = total
                cambio = 0.0
            else:
                try:
                    monto = float(recibido.get())
                    if monto < total:
                        messagebox.showerror("Pago insuficiente", f"Se requieren al menos ${total:,.2f}.", parent=ventana)
                        return
                except ValueError:
                    messagebox.showerror("Monto invalido", "Ingresa una cantidad valida.", parent=ventana)
                    return
                cambio = monto - total

            self.guardar_ticket(
                total_servicios=self.calcular_subtotales()[0],
                total_productos=self.calcular_subtotales()[1],
                subtotal=self.calcular_subtotales()[0] + self.calcular_subtotales()[1],
                total=total, metodo=metodo.get(), monto=monto, cambio=cambio
            )
            ventana.destroy()
            messagebox.showinfo(
                "Venta completada",
                f"Pago registrado correctamente.\\nCambio: ${cambio:,.2f}\\n\\nEl ticket .txt fue guardado."
            )
            self.nueva_venta()

        self.boton(ventana, "CONFIRMAR PAGO Y GENERAR TICKET", confirmar_pago,
                   self.color_verde).pack(fill="x", padx=28, pady=22)

    def guardar_ticket(self, total_servicios, total_productos, subtotal, total,
                       metodo, monto, cambio):
        fecha = datetime.now()
        nombre_seguro = "_".join(self.cliente.split())
        archivo = Path.cwd() / f"ticket_{nombre_seguro}_{fecha.strftime('%Y-%m-%d_%H-%M-%S')}.txt"

        with open(archivo, "w", encoding="utf-8") as f:
            f.write("=============================================\\n")
            f.write("             BARBERIA EL PELON               \\n")
            f.write("                TICKET DE COMPRA             \\n")
            f.write("=============================================\\n")
            f.write(f"Fecha:    {fecha.strftime('%d/%m/%Y %H:%M:%S')}\\n")
            f.write(f"Cliente:  {self.cliente}\\n")
            f.write(f"Atendio:  {self.peluquero}\\n")
            f.write("---------------------------------------------\\n")
            f.write("SERVICIOS:\\n")
            if self.servicios_elegidos:
                for sid in self.servicios_elegidos:
                    nombre, precio = servicios[sid]
                    f.write(f" • {nombre:<30} ${precio:.2f}\\n")
            else:
                f.write(" • Sin servicios\\n")
            f.write("\\nPRODUCTOS:\\n")
            if self.productos_elegidos:
                for nombre, cantidad in self.productos_elegidos.items():
                    importe = productos[nombre] * cantidad
                    f.write(f" • {cantidad}x {nombre:<27} ${importe:.2f}\\n")
            else:
                f.write(" • Sin productos\\n")
            f.write("---------------------------------------------\\n")
            f.write(f"Subtotal Servicios:                 ${total_servicios:.2f}\\n")
            f.write(f"Subtotal Productos:                 ${total_productos:.2f}\\n")
            f.write(f"Compra de Membresia VIP:             ${500 if self.compro_membresia else 0:.2f}\\n")
            f.write(f"Descuento:                           ${self.descuento:.2f}\\n")
            f.write(f"Propina:                             ${self.propina:.2f}\\n")
            f.write(f"TOTAL A PAGAR:                       ${total:.2f}\\n")
            f.write(f"Tipo de pago:                        {metodo}\\n")
            f.write(f"Monto pagado:                        ${monto:.2f}\\n")
            f.write(f"Cambio a devolver:                   ${cambio:.2f}\\n")
            f.write("=============================================\\n")

        self.ultimo_ticket = str(archivo)

# -----------------------------------------------------------------------------
# 3. EJECUCION
# -----------------------------------------------------------------------------

if __name__ == "__main__":
    root = tk.Tk()
    app = BarberiaApp(root)
    root.mainloop()
