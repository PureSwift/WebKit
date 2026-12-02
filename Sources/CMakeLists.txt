
webkit_add_library(WPEWebKit)
target_link_libraries(WPEWebKit PUBLIC
  CacaoRender)

webkit_add_library(CacaoWebKit)
target_link_libraries(CacaoWebKit PUBLIC
  WPEWebKit
  Cacao
  CacaoHost)
