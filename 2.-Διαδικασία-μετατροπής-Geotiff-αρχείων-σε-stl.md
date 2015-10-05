Για την μετατροπή των αρχείων Geotiff σε stl χρησιμοποιήθηκε το ΕΛ/ΛΑΚ για GIS, [Cosmo](http://www.opengis.es/) και το πρόσθετο του [DEMto3D](http://demto3d.com/).
Πιο συγκεκριμένα, οι παράμετροι που ορίστηκαν στο πρόσθετο DEMto3D είναι:

**Α. Σαμοθράκη:**

Spacing:0.2mm

Height:100mm

Width:100mm

Terrain Exaggeration:2

Height Base:0m


**B. Πήλιο:**

Spacing:0.2mm

Height:100mm

Width:95.02mm

Terrain Exaggeration:2

Height Base:0m


**Γ. Υμηττός:**

Spacing:0.2mm

Height:100mm

Width:54.87mm

Terrain Exaggeration:2

Height Base:0m


Τα παραγόμενα αρχεία STL απλοποιήθηκαν στο [Meshlab](http://meshlab.sourceforge.net/) με τον αλγόριθμό _Quadric Edge Collapse Decimation_. 
Οι παράμετροι απλοποίησης για κάθε ανάγλυφο είναι στο φάκελο mlx.

Στην συνέχεια στο [Blender](https://www.blender.org/) προστέθηκε ανάγλυφο αποτύπωμα με τον τίτλο της περιοχής (π.χ. Σαμοθράκη-ΕΛ/ΛΑΚ) και έγινε rescale όλων των αξόνων κατά 0.1.