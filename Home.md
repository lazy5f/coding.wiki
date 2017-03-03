### [Tutorials](https://github.com/lazy5f/tutorial)
* PyQt tutorial (for action games)

### vtk & numpy
* Building polydata (vertices, lines, polygons, triangle strips)

  ```python
  P = vtk.vtkPoints()
  P.SetData(dsa.numpyTovtkDataArray(np.array([(0, 0, 0), (0, 1, 0), (0, 0, 1)])))
  C = vtk.vtkCellArray()
  C.InsertNextCell(P.GetNumberOfPoints(), range(P.GetNumberOfPoints()))
  x = vtk.vtkPolyData()
  x.SetPoints(P)
  x.SetVerts(C)
  ```
