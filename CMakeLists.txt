cmake_minimum_required(VERSION 3.1)
project(mysql)

set(MYSQL_PLUGIN_VERSION "R41-4")

option (BUILD_TESTS "Build tests" OFF)

list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/cmake")
list(APPEND CMAKE_MODULE_PATH "${PROJECT_SOURCE_DIR}/libs/cmake")

if(UNIX)
	#hide non-exported symbols
	set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fvisibility=hidden")
	set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fvisibility=hidden")
endif()

option (USE_BUNDLED_MARIADB "Use bundled MariaDB Connector/C" OFF)
option (USE_BUNDLED_BOOST "Use bundled Boost headers" OFF)

if(USE_BUNDLED_MARIADB)
	set(_BUNDLED_MARIADB_ROOT "${PROJECT_SOURCE_DIR}/libs/mariadb-connector-c")
	if(EXISTS "${_BUNDLED_MARIADB_ROOT}/include/mysql.h")
		set(MYSQLCAPI_ROOT_DIR "${_BUNDLED_MARIADB_ROOT}" CACHE PATH "Bundled MariaDB Connector/C root.")
		if(NOT MYSQLCAPI_INCLUDE_DIR)
			set(MYSQLCAPI_INCLUDE_DIR "${_BUNDLED_MARIADB_ROOT}/include" CACHE PATH "Bundled MariaDB Connector/C include path.")
		endif()
	endif()
endif()


find_package(MySQLCAPI REQUIRED)

set(Boost_USE_STATIC_LIBS ON)
find_package(Boost 1.57 QUIET)
if(NOT Boost_FOUND AND USE_BUNDLED_BOOST)
	set(_BUNDLED_BOOST_ROOT "${PROJECT_SOURCE_DIR}/libs/boost")
	if(EXISTS "${_BUNDLED_BOOST_ROOT}/boost/version.hpp")
		set(Boost_FOUND ON)
		set(Boost_INCLUDE_DIR "${_BUNDLED_BOOST_ROOT}")
		message(STATUS "Using bundled Boost headers from ${_BUNDLED_BOOST_ROOT}")
	else()
		set(BOOST_ROOT "${BOOST_ROOT}" CACHE PATH "Set the Boost root folder.")
		mark_as_advanced(CLEAR BOOST_ROOT)
		message(FATAL_ERROR "Could NOT find Boost; specify additional path.")
	endif()
elseif(NOT Boost_FOUND)
	message(FATAL_ERROR "Could NOT find Boost; specify additional path.")
endif()
mark_as_advanced(BOOST_ROOT Boost_DIR)

if(EXISTS "${PROJECT_SOURCE_DIR}/libs/samp-log-core/CMakeLists.txt")
	set(LOGCORE_INSTALL_DEV OFF CACHE BOOL "" FORCE)
	add_subdirectory(libs/samp-log-core)
	if(NOT LOGCORE_INCLUDE_DIR)
		set(LOGCORE_INCLUDE_DIR "${PROJECT_SOURCE_DIR}/libs/samp-log-core/include")
	endif()
else()
	find_package(log-core REQUIRED CONFIG)
endif()

if(NOT TARGET fmt)
	add_subdirectory(libs/fmt)
endif()
mark_as_advanced(FMT_DOC FMT_INSTALL FMT_PEDANTIC FMT_TEST FMT_USE_CPP11)


add_subdirectory(src)
