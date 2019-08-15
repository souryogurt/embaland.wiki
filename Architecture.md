Welcome to the embaland wiki!
![class diagran](https://www.plantuml.com/plantuml/svg/RLHDQ-Cm4BthLmZsuh2Ro-wo1n5AJUDIGng3xOPsbqKezcHHuoyiAKjfqzzUIPRjkCd5ZDvetdipO_jQIDPALHO8PGKJ0hUmUqLuZhDQLP9W9kkIPvHNakwOa3--8_oEUSMbDpFHFt11ewJNGW5C034Sr1rc16_hka37db--DB1OQ5N9iwihRBKk5OuLzVOPCgalVi4DQy6uwY232D17_J2neIRsQKxMv0ZD36RjdfORspR3yjoRibiuXwBBFzUyydenYsYN1z398zAkyU9jFkzvdMzz4LlN1HSJpsVEZgXBMXRJ389AbNeQGXMM8tcukGcI1E4WZgEOHWyfZMxfNPIaz3wuZ-AdFXEkmpJqL-5lFmsZDRtrmrMm79CRdLhIu34DuhM_edV-UhaAnadpIk-bog3Roa4LUrOHlDc73ZTeertfAK5Bnj2z2NG0l3-radylNPqHrnR2Nt7M0fFWdGjzmvQWzqC6PvFo78HiwnVlqm3xktrNWxPfwxqNXN8xqZgzqV05lqTa5chtF3Rk90uS_ZTrAxl12TNkc76zsITTQD29u4dtduoS5pjplGOPr2R3S9-DULlDeShr5YGlGPSIhFJt--idbQVTd4niO4G8NUjI_Jlu0000)
```
@startuml

class ref{
 - count: atomic_int_fast32
 ~ init()
 ~ get()
 ~ put(release: ref_release): bool
}

class type<<static>> {
 - release: ref_release
}

class object{
 # parent: object
 # set: set
 # type: type
 # init(type: type)
 # get(): object
 # put()
 # add(parent: object)
 # del()
 # join(set: set)
 # leave()
}
ref <|-- object

class set {
 # list: object
 # init(type: type)
}
object <|--set

enum result {
 SUCCESS
 ERROR_OUT_OF_HOST_MEMORY
 ERROR_INITIALIZATION_FAILED
 ERROR_INVALID_EXTERNAL_HANDLE
}

class instance {
 - vulkan: VkInstance
 - presenter: presenter
 ~ get_presenter([out]presenter: presenter): result
 + create(vulkan: VkInstance, [out]instance: instance): result
 + destroy()
}
object <|--instance

class presenter {
 ~ create(emb: instance, [out]presenter:presenter): result
}
set <|-- presenter

class viewport {
 - surface: VkSurface
 - emb: instance
 + create(emb: instance, surface: VkSurface, [out]viewport: viewport): result
 + release()
 + render(timeout: uint64_t): result
}
object <|-- viewport

@enduml
```