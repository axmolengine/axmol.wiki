# DrawNode v2

***  work in progress ***
Not finished!!! 
Content isn't stabil yet!

## DrawNode v2 - New API
- `drawPie()`

Having 4 different drawing modus

![image](https://github.com/axmolengine/axmol/assets/8652787/1431d2cc-4590-4059-af4a-4c5005f0abf0)


- `Filled Polygon` and `DrawNodeVersion`

![image](https://github.com/axmolengine/axmol/assets/8652787/af6042ac-2e93-49ea-b583-94c4e5c375e5)

v1 = Yellow
v2 = Orange

Each 'drawPolygon()' behavior can be controlled separately with 'DrawNodeVersion':

`setDNVersion()`
- `DrawNode::DrawNodeVersion::v1`  (cocos2dx/axmol 1.x/2.0)  
- `DrawNode::DrawNodeVersion::v2`  (axmol 2.1)

Source snippet:
```c++
for (int iy = 0; iy < 5; iy++)
{
	x = 0;
	for (int ix = 0; ix < 13; ix++)
	{
		vertices[0] = Vec2(x + o + w, y + o - h);
		vertices[1] = Vec2(x + o + w * 2, y + o);
		vertices[2] = Vec2(x + o + w * 2 + h, y + o + w);
		vertices[3] = Vec2(x + o + w * 2, y + o + w * 2);

		if (AXRANDOM_0_1() > 0.5f)
		{
			drawNode1->setDNVersion(DrawNode::DrawNodeVersion::v1);
			color = Color4F::YELLOW;
		}
		else
		{
			drawNode1->setDNVersion(DrawNode::DrawNodeVersion::v2);
			color = Color4F::ORANGE;
		}
		drawNode1->drawPolygon(vertices, 4, Color4F(0.7f, 0.7f, 0.7f, 0.5f), 1, color);
		x += 70;
	}
	y += 80;
}
```

- `Individual Thickness`
  - Optional parameter on the most `'draw*()'` methods.
  - Default value: `1.0f`

- `Scale/Rotation/Position`
```
Scale:
    setDNScale()
    setDNScaleX()
    setDNScaleY()
Rotation:
    setDNRotation()
    getDNRotation()
    setDNCenter()
    getDNCenter()
Position:
    setPosition()
    getPosition()
```

## DrawNode - Tricks 'n' Tips
### Performance
- `Filled Polygon`
   - using Poly2Tri for triangulation and has the same restrictions => no checks on drawPolygon()

- `Individual Thickness`
   - `Thickness = 1.0f` (default) is the fastest.
  

### Restrictions
- `Filled Polygon`/Poly2Tri restrictions:
   
   Since there are no Input validation of the data given for triangulation you need to think about this:
   - Poly2Tri does not support repeat points within epsilon.
   - If you have a cyclic function that generates random points make sure you don't add the same coordinate twice.
   - If you are given input and aren't sure same point exist twice you need to check for this yourself.

- `Individual Thickness`

Thickness values > ~4 showing artefakts on open polygons (e.g. `drawPie()` example)
![image](https://github.com/axmolengine/axmol/assets/8652787/6e0962e6-08b1-4eef-ab0e-e1500787ca83)
