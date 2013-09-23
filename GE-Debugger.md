Nice-to-haves (there's a lot):
 * Current and pending display lists.
 * List ops and set breakpoints on them.
 * Current cmd / matrix / address states.
 * Break on draws / flushes.
 * Current framebuffer (for seeing draws as they happen.)
 * Other framebuffers (when cached / collected?)
 * Current display buffer (to see when it flips.)
 * Texture decoding / preview (from list state.)
 * Other textures (when cached / collected?)
 * Disable caches (vertex, texture.)
 * Visualize vertexes (red overlay, bounds, something?)
 * Break on next list execution.
 * Break on the usage of a texture.
 * Break on next frame.
 * Break on particular cmd change.
 * Break on vertex bounding box.
 * Break on signal / call / ret / etc.?
 * Break on block transfer?
 * Kill displaylist.
 * Skip / force jump in displaylist (e.g. set pc.)
 * Modify list ops.
 * Modify cmd state?  Could just ExecuteOp()?
 * Conditional breaks (e.g. only when vtype matches morph mask)?  Could get really hairy.

User interface ideas:
 * Lots of state.  Maybe watch certain values (can also set breaks), and have an "all" tab?
 * Current framebuffer is important, probably needs "center stage".
 * Perhaps top-level tabs: "Drawing" (current list, state, framebuffer), "Framebuffers", "Textures", "Lists" (possibly?  to see other lists...), "Matrices".
 * Thinking top-level tabs on top, renderbuffer right below that, list panel on the left, state panel on the right (might have tabs itself.)
 * Current texture may be important, could be shown next to the renderbuffer.