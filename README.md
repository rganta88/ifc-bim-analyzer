# IFC BIM Analyzer

Python tool for extracting and analysing MEP elements 
from IFC building models using ifcopenshell.

## What This Does
- Parses IFC2X3 files exported from Autodesk Revit 2026 sample hvac project
- Extracts MEP flow elements (ducts, pipes, fittings, terminals)
- Maps elements to building storeys
- Identifies mechanical equipment misclassified as IfcBuildingElementProxy

## Tech Stack
- Python
- ifcopenshell
- Google Colab

## Model Used
Autodesk Revit 2026 — Snowdon Towers Sample HVAC
IFC Schema: IFC2X3 Coordination View 2.0

## Key Learnings
- IFC2X3 uses IfcFlowSegment for both ducts and pipes
- Mechanical equipment exports as IfcBuildingElementProxy in IFC2X3
- Keyword filtering needed to distinguish ducts from pipes
- Unit conversion required (feet to mm) for Revit exports

## Author
Rakesh Ganta — Senior MEP BIM Engineer
12 years Revit/BIM experience | Python automation learner
