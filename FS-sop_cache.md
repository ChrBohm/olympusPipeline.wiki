`${SGTK_HIP}/geometry/${NAME}/`chs("opname")`/`chs("variant")`/v`chs3("version")`/${ENTITY}_${TASK}_${NAME}_`chs("opname")`_`chs("variant")`_v`chs3("version")`.${F4}.bgeo.sc`

hou.pwd().hdaModule().local_render(kwargs)

from commshoudinilib.nodes.sopnode.cm_sop_cache import Cm_sop_cache

def create_fetch(kwargs):
    cm_sop_cache = Cm_sop_cache(kwargs["node"])
    cm_sop_cache.create_fetch()

def local_render(kwargs):
    cm_sop_cache = Cm_sop_cache(kwargs["node"])
    cm_sop_cache.local_render()

def update_version(kwargs):
    cm_sop_cache = Cm_sop_cache(kwargs["node"])
    cm_sop_cache.update_version()

def change_ui(kwargs):
    cm_sop_cache = Cm_sop_cache(kwargs["node"])
    cm_sop_cache.change_ui(kwargs)