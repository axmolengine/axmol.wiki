# DrawNode 2.0

***  work in progress ***
Not finished!!! 
Content isn't stabil yet!

## DrawNode - New API
- drawPie()
- Filled Polygon
- Individual Thickness
- Scale/Rotation

## DrawNode - Tricks 'n' Tips
### Performance
- `Filled Polygon`
   - using Poly2Tri for triangulation and has the same restrictions => no checks on drawPolygon()

- `Individual Thickness`
   - `Thickness = 1.0f` (default) is the fastest.
  

### Restrictions
- `Filled Polygon`/Poly2Tri restrictions:
   
   Since there are no Input validation of the data given for triangulation you need to think about this:
   - Poly2Tri/drawPolygon() does not support repeat points within epsilon.
   - If you have a cyclic function that generates random points make sure you don't add the same coordinate twice.
   - If you are given input and aren't sure same point exist twice you need to check for this yourself.