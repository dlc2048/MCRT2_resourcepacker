
project(MCRT2ResourcePacker LANGUAGES NONE)
cmake_minimum_required(VERSION 3.7 FATAL_ERROR)

set(NEUTRON_LIBRARY_TARGET_NAME "endf8R0_260")

set(CPACK_PACKAGE_NAME "MCRT2_${NEUTRON_LIBRARY_TARGET_NAME}")
set(CPACK_PACKAGE_VENDOR  "SNU RPLAB")
set(CPACK_PACKAGE_VERSION "0.0.1")
set(CPACK_PACKAGE_CONTACT "dlc2048@snu.ac.kr")
set(CPACK_PACKAGE_INSTALL_DIRECTORY "MCRT2")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Neutron library package for MCRT2")

if( WIN32 )
  set(INSTALL_ROOT
  ""
  )
else( WIN32 )
  if( UNIX AND NOT APPLE )
    set(INSTALL_ROOT
      "/usr/local/MCRT2/"
    )
  else()
    set(INSTALL_ROOT
      "/usr/local/MCRT2/"
    )
  endif()
endif()

install(DIRECTORY ${NEUTRON_LIBRARY_TARGET_NAME} DESTINATION ${INSTALL_ROOT}resource/neutron)


if( WIN32 )
  set(CPACK_GENERATOR "WIX")
  
  set(CPACK_WIX_PRODUCT_GUID "627E5F73-D982-4C9B-8E14-A1253B498BEF")
  set(CPACK_WIX_UPGRADE_GUID "79B2A4A6-D283-4609-916B-0645B7FEED1C")
  
  set(CPACK_WIX_LICENSE_RTF   "${CMAKE_CURRENT_SOURCE_DIR}/license.rtf")
  
else( WIN32 )
  if( UNIX AND NOT APPLE )  # No Apple
    set(OS_RELEASE_FILE "/etc/os-release")
    if (EXISTS ${OS_RELEASE_FILE})
      file(READ ${OS_RELEASE_FILE} OS_RELEASE_CONTENTS)
      
      if(OS_RELEASE_CONTENTS MATCHES "ID=debian")
        set(IS_DEBIAN TRUE)
      elseif(OS_RELEASE_CONTENTS MATCHES "ID=ubuntu")
        set(IS_DEBIAN TRUE)
      else()  # FUTURE
        set(IS_DEBIAN FALSE)
      endif()
      
      if( IS_DEBIAN )
        set(CPACK_GENERATOR "DEB")
        set(CPACK_DEBIAN_PACKAGE_ARCHITECTURE amd64) 
      endif()
    endif()
  endif()
endif()
include(CPack)