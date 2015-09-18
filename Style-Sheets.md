#CSS & LESS#

All of the styles live in
```
src/styles/
```
and are broken up into manageable files.

The main style sheet is **style.less**


There are a few **helper mixins** in the _src/styles/helpers.less_ file such as

```
// Positioning shortcuts
.x(50) 					// which once compiled becomes left:50px;
.y(50) 					// which once compiled becomes top:50px;

.position( x, y ) 			// which once compiled becomes top:Ypx; left:Xpx;
.position( top, right, bottom, left )
.position( top, right, bottom, left, z-index )

// Size shortcuts
.size(150px) 				// which when compiled becomes width:150px; height:150px;
.size(150px,75px)			// which when compiled becomes width:150px; height:75px;

.w( 50px )				// which when compiled becomes width:50px;
.h( 75px )				// which when compiled becomes height:75px;

.user-select()				// prevents textfields being selectable for example

.clearfix() 				// inserts the clear-fix hack for clearing floating elements
```