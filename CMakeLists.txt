# edebug - An Emacs Lisp debugger.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-edebug VERSION 1.24 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_edebug "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME edebug
  VERSION 1.24
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base xemacs-devel
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    advise-eval-region.elc cl-read.elc cl-specs.elc cust-print.elc
    edebug-cl-read.elc edebug.elc eval-reg.elc

  EXTRA_SOURCES README
)
