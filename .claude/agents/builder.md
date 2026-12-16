---
name: builder
description: Use after the floor plan is approved to create the property data and page
---
Turn the approved plan into property.json using the same schema as the existing file (rooms: name,x,y,w,d,floor,note,items[x,y,w,d,h,color]). Match colors and major furniture to photos. Run python3 build.py. Do not change template.html unless asked.
