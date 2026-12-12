# -*- coding: utf-8 -*-
import os
from datetime import datetime
import FreeCAD as App
import Part, MeshPart
from FreeCAD import Vector as V

# Milímetros. Doble cara. Voltear sobre el eje Y.
DIAMETRO = 39.0
GROSOR = 3.3
INCRUSTACION = 0.6
if DIAMETRO <= 0 or not 0.4 <= INCRUSTACION <= (GROSOR-0.4)/2:
    raise ValueError("Revisa el diámetro, la incrustación y el grosor.")

r = DIAMETRO/2
k = r/126
z = GROSOR-INCRUSTACION
eje = V(0,0,1)
disco = Part.makeCylinder(r,GROSOR)
disco = disco.makeFillet(min(.32,GROSOR/5,r/60),
                         [a for a in disco.Edges if a.isClosed()])
surco = Part.makeTorus(87*k, 2.2*k, V(0,0,GROSOR+0.55*k))
def reverso(forma):
    copia = forma.copy()
    copia.rotate(V(0,0,GROSOR/2), V(0,1,0), 180)
    return copia

disco = disco.cut(surco).cut(reverso(surco))

# Contorno CP trazado a partir de la fotografía. Cada terna define
# los dos puntos de control y el extremo de una curva de Bézier.
def xy(x,y):
    return V((x-141.5)*k,(127-y)*k,z)

inicio = (105,88)
trazo = [
    (203,88), (214,88,221,97,217,107), (211,123),
    (208,131,202,134,194,134), (164,134), (149,170.5),
    (125,170.5), (151,108.5), (175,108.5), (170,120),
    (188,120), (191,120,192,119,193,116), (196,107),
    (197,104,195,103,192,103), (112,103),
    (108,103,107,104,105.5,108), (94.5,134),
    (93.5,136,95,137,97,137), (132,137), (124.5,155),
    (81,155), (69,155,65,147,69,137), (84,102),
    (87,94,95,88,105,88)
]
p = xy(*inicio)
aristas = []
for segmento in trazo:
    q = xy(*segmento[-2:])
    if len(segmento)==2:
        aristas.append(Part.makeLine(p,q))
    else:
        curva = Part.BezierCurve()
        curva.setPoles([p,xy(*segmento[:2]),xy(*segmento[2:4]),q])
        aristas.append(curva.toShape())
    p = q
logo = Part.Face(Part.Wire(aristas)).extrude(eje*INCRUSTACION)

# Ocho marcas a ras, recortadas por el canto redondeado.
marca = Part.makeBox(38*k,24*k,INCRUSTACION,V(93*k,-12*k,z))
marca = marca.makeFillet(1.3*k,[a for a in marca.Edges if a.BoundBox.ZLength > 0.001])
marca = disco.common(marca)
negros = [logo]
for i in range(8):
    copia = marca.copy()
    copia.rotate(V(),eje,i*45)
    negros.append(copia)
marcas = Part.makeCompound(negros[1:])
negro = Part.makeCompound(negros + [reverso(x) for x in negros])
blanco = disco.cut(negro)
if len(blanco.Solids)!=1 or len(negro.Solids)!=18 or abs(
        blanco.Volume+negro.Volume-disco.Volume)>0.001:
    raise RuntimeError("Verifica las dimensiones del diseño.")

doc = App.newDocument("Ficha_CP_Doble")
salida = os.path.join(os.path.expanduser("~"),"Ideas3D_Exportaciones",
                      "Ficha_CP_Doble",datetime.now().strftime("%Y%m%d_%H%M%S_%f"))
os.makedirs(salida)
mallas = []
tinta = (0.055,0.055,0.06)
for nombre,forma,color in [
        ("Base_Blanca", blanco, (0.97,0.96,0.94)),
        ("CP_Anverso", logo, tinta),
        ("CP_Reverso", reverso(logo), tinta),
        ("Marcas_Anverso", marcas, tinta),
        ("Marcas_Reverso", reverso(marcas), tinta)]:
    if not forma.isValid():
        raise RuntimeError(nombre)
    objeto = doc.addObject("Part::Feature",nombre)
    objeto.Shape = forma
    if App.GuiUp:
        objeto.ViewObject.ShapeColor = color
        objeto.ViewObject.DisplayMode = "Shaded"
        objeto.ViewObject.Deviation = 0.1
    malla = MeshPart.meshFromShape(Shape=forma,LinearDeflection=0.008,
                                    AngularDeflection=0.08,Relative=False)
    if not malla.isSolid():
        raise RuntimeError("Malla abierta en "+nombre)
    malla.write(os.path.join(salida,nombre+".stl"))
    mallas.append((nombre,malla.Topology))
doc.recompute()
if App.GuiUp:
    import FreeCADGui as Gui
    vista = Gui.activeDocument().activeView()
    vista.viewTop()
    vista.fitAll()
doc.saveAs(os.path.join(salida,"Ficha_CP_Doble.FCStd"))
App.Console.PrintMessage(salida+"\n")

# Ensamblaje 3MF estándar, sin perfil de impresora.
from zipfile import ZipFile, ZIP_DEFLATED
import xml.etree.ElementTree as ET
sub = ET.SubElement
modelo = ET.Element("model",unit="millimeter",xmlns="http://schemas.microsoft.com/3dmanufacturing/core/2015/02")
rec = sub(modelo,"resources")
mat = sub(rec,"basematerials",id="1")
sub(mat,"base",name="Blanco",displaycolor="#FFFFFF")
sub(mat,"base",name="Negro",displaycolor="#111111")
for i,(nombre,(puntos,caras)) in enumerate(mallas,2):
    obj = sub(rec,"object",id=str(i),type="model",name=nombre,pid="1",pindex=str(int(i!=2)))
    mesh = sub(obj,"mesh")
    vs = sub(mesh,"vertices")
    for v in puntos:
        sub(vs,"vertex",x=str(v.x),y=str(v.y),z=str(v.z))
    ts = sub(mesh,"triangles")
    for a,b,c in caras:
        sub(ts,"triangle",v1=str(a),v2=str(b),v3=str(c))
grupo = sub(rec,"object",id="10",type="model",name="Ficha CP doble")
partes = sub(grupo,"components")
for i in range(2,7):
    sub(partes,"component",objectid=str(i))
sub(sub(modelo,"build"),"item",objectid="10")
with ZipFile(os.path.join(salida,"Ficha_CP_Doble.3mf"),"w",ZIP_DEFLATED) as paquete:
    paquete.writestr("[Content_Types].xml",'<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="model" ContentType="application/vnd.ms-package.3dmanufacturing-3dmodel+xml"/></Types>')
    paquete.writestr("_rels/.rels",'<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"><Relationship Id="rel1" Target="/3D/3dmodel.model" Type="http://schemas.microsoft.com/3dmanufacturing/2013/01/3dmodel"/></Relationships>')
    paquete.writestr("3D/3dmodel.model",ET.tostring(modelo,encoding="utf-8",xml_declaration=True))
