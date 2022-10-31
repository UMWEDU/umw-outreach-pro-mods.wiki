Some of the new Block Editor block types share characteristics that lend themselves to reusing components or templates. Some examples:

*   Several components have lists that scroll horizontally on mobile in the same way.
    
*   There are a couple of carousels that could feasibly be handled with the same library.
    
*   Card grids could share the surrounding grid structure.
    

## Solutions

We can write shared React components that are composed into the actual block type components. For instance, a `HorizontalScroll` component could be used in all block types that have that feature.

## Risks and considerations

If any such shared components are needed in both PHP and React contexts, we must consider whether to use ServerSideRender to perhaps allow them to share code, or to just implement it twice, since WordPress strongly discourages new development using ServerSideRender. However, no instances of these needing to be shared outside React components are now known, so we hope this risk is moot.