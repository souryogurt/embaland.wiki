Welcome to the embaland wiki!
![class diagran](https://www.plantuml.com/plantuml/svg/VLJBRgCm5DtxAopDXgZ9PcQ7egfCGbMa94X0gqutbaDkHcu98DjaLFNnxMDZG-pqiRFFVPnpxZLS2Kcvx0uLGcL5XS1ms18E-nU4PxXikbg6cChcm4h2QadsLCXVFn5-nwncCfZeqr-m1rjAsau6mvb31LJ09CJRfgdGcqiZdrkOpvK0oShBIznJslmGdpNmAvlj8vHI5Vp0BUMWHPvWZGgma3hekwOAHrA4Bup-0PXefFVXDxh0saiVfRjTy96h3-sWCZcF3Qi3oze3IleHLEmDMJju_ZgRkHIEALM4UqiL4_9SnvbSqz24-vw3LmHrTx334rtLTupNlqb-krZ4UMukSPQb6Kbl2v9UaviqByWwNgVP7pUQR98YYLR9GrGawOPSHyagNle9Togy9F5z4MURQ4Lkeiro5VkBOhLQRrs2MUwngvve7UAxfyJY6csLKZLMuCRpUBLlwmG4NdWIEZRrY4eEL49mQZxr9DXL2ScRv-2B2GwvheMHK7ju7rZSx2d-HfZXqRiTLtzowD0S6Vnh6oxDf4J7zxG4FQhS73MgyaBFasFR5pIMJRtc7sPcloxpVDNZtfaf-ooV6N86vp4WTAMwgF_9Vm00)
```
@startuml

class emb_ref{
 - count: atomic_int_fast32
 ~ init()
 ~ get()
 ~ emb_ref_put(emb_ref_release): bool
}

class emb_type<<static>> {
 - release: emb_ref_release
}

class emb_object{
 # parent: emb_object
 # set: emb_set
 # type: emb_type
 + init(emb_type)
 + get(): emb_object
 + put()
 + add(parent: emb_object)
 + del()
 + join(emb_set)
 + leave()
}
emb_ref <|-- emb_object

class emb_set {
 # list: emb_object
 + init(emb_type)
}
emb_object <|--emb_set

enum emb_result {
 EMB_SUCCESS
 EMB_ERROR_OUT_OF_HOST_MEMORY
 EMB_ERROR_INITIALIZATION_FAILED
 EMB_ERROR_INVALID_EXTERNAL_HANDLE
}

class emb_instance {
 - vulkan: VkInstance
 - presenter: emb_presenter
 ~ get_presenter(emb_presenter): emb_result
 + create(VkInstance, emb_instance)
 + destroy()
}
emb_object <|--emb_instance

class emb_presenter {
 ~ create(emb_instance, emb_presenter): emb_result
}
emb_set <|-- emb_presenter

class emb_viewport {
 - surface: VkSurface
 - emb: emb_instance
 + create(emb_instance, VkSurface, emb_viewport): emb_result
 + release()
 + render(emb: emb_instance): emb_result
}
emb_object <|-- emb_viewport

@enduml
```