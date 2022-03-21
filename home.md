DEPLOY ACCESS TOKEN: Bkri_RcUTMxHkkz72ykp

Clone access token: G6aDQhxcJzywsaSX2zom

This is the wiki for LAYA developers. It lays out the general architecture for LAYA. For description of single functions, please consult the file.

[toc]

# General architecture

![general-arh.svg](uploads/d2acd499de2d146ccd186f56c018fb4f/general-arh.svg)

# Component dependency

This is a component dependency graph, created with dependency-cruiser. It gives an overview of the structure of the project. However, dependencies between components are not depicted (e.g. course-edit.vue importing all of the course-edit-tools).

![dependencies.svg](uploads/99930f282d7baaa1407a81f75465a371/dependencies-2.svg)

## Locale files

This lists all localization files. Structure remains the same for all of these, this is just for completion purposes.

![dependencies-i18n.svg](uploads/14bee0e19c22a22eda06f02a23dafaff/dependencies-i18n.svg)

## Editing process

This diagram is intended to visualize how the course editing is displayed. Depending on the route, Vue is displaying courseDetail.vue. Then, depending on the user's role, the course _and_  either course editing toolbox or content block editing tools are displayed.

![editing.svg](uploads/200989f56e71fdaea34df2f801d72a4e/editing.svg)