# General Structure of a levels.xml file
`<levels gameAttribute="">
     
     <level flag="start"/>     

     <level levelAttribute="">
          
          <sprite spriteAttribute="">Text</sprite>

     </level>

     <level flag="end"/>  

     <level flag="credits"/>  

</levels>`
# Various attributes that can be used within levels.xml
## `<levels>` tag
* `gameTitle` - defines the title of this Storyboard2D game, will appear in the graphical window
* `gameFont` - defines a custom TrueType font to use for rendering text in the game