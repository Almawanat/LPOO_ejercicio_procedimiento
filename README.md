# LPOO_ejercicio_procedimiento

void setup() {
  size(800, 800);
}

void draw() {

  if (mousePressed) {
    dibujoFiguras(mouseX, mouseY, 200, 100);
}
}

void dibujoFiguras(float x, float y, float w, float h) {

  float ew = w/2;
  float eh = h/2;
  float d = min(w, h);
  
  fill(255);
  rect(x, y, w, h);
  
  fill(#A28BC1);
  stroke(#DE487C);

rect(x + w * 0.10, y + h * 0.60, ew * 0.6, eh * 0.6);
line(x, y + h/2, x + w, y + h * 0.50);
circle(x + w * 0.25, y + h * 0.25, d * 0.25);
ellipse(x + w * 0.75, y + h * 0.25, ew * 0.75, eh * 0.50);
triangle(x + w * 0.60, y + h * 0.90, x + w * 0.75, y + h * 0.70, x + w * 0.90, y + h * 0.90);
}
