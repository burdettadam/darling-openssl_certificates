project(OpenSSL-Certificates)

cmake_minimum_required(VERSION 3.13)

if(COMMAND cmake_policy)
	cmake_policy(SET CMP0003 NEW)
	cmake_policy(SET CMP0005 NEW)
endif(COMMAND cmake_policy)

find_package(PkgConfig REQUIRED)
pkg_search_module(OPENSSL REQUIRED openssl)
find_program(OPENSSL_EXECUTABLE NAMES openssl)
if(NOT OPENSSL_EXECUTABLE)
	message(FATAL_ERROR "An OpenSSL command is required to prepare certificate aliases")
endif()
include(darling_install_guest)

set(HASH_DIRECTORY "${CMAKE_BINARY_DIR}/certs")
file(MAKE_DIRECTORY "${HASH_DIRECTORY}")
file(GLOB certificates CONFIGURE_DEPENDS LIST_DIRECTORIES true
	"${CMAKE_CURRENT_SOURCE_DIR}/certs/*.crt")
list(SORT certificates)
if(NOT certificates)
	message(FATAL_ERROR "Certificate source recipe selected no certificates")
endif()
# The source recipe selects certificates at configure time. Content changes
# must also rerun configuration, because the aliases depend on those bytes.
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${certificates})

function(hash_certificate cert output)
	if(NOT EXISTS "${cert}" OR IS_DIRECTORY "${cert}" OR IS_SYMLINK "${cert}")
		message(FATAL_ERROR "Certificate input is not a regular source file: ${cert}")
	endif()
	execute_process(
		COMMAND "${OPENSSL_EXECUTABLE}" x509 -noout -subject_hash_old -in "${cert}"
		RESULT_VARIABLE status
		OUTPUT_VARIABLE hash
		ERROR_VARIABLE error
		OUTPUT_STRIP_TRAILING_WHITESPACE
		TIMEOUT 15
	)
	string(LENGTH "${hash}" hash_length)
	if(NOT status STREQUAL "0" OR NOT hash_length EQUAL 8 OR NOT hash MATCHES "^[0-9a-f]+$")
		message(FATAL_ERROR "Cannot calculate certificate alias for ${cert}: ${status} ${error}")
	endif()
	set(${output} "${hash}" PARENT_SCOPE)
endfunction()

set(certificate_component "${CMAKE_INSTALL_DEFAULT_COMPONENT_NAME}")
set(certificate_destination "System/Library/OpenSSL/certs")
set(bundle_destination "System/Library/Security/Certificates.bundle")
foreach(directory IN ITEMS
	"System/Library/OpenSSL"
	"${certificate_destination}"
	"System/Library/Security"
	"${bundle_destination}"
	"${bundle_destination}/Contents"
	"${bundle_destination}/Contents/Resources")
	darling_install_guest_directory(ARCHIVE certificate-resources PATH "${directory}"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0755 COMPONENT "${certificate_component}")
endforeach()

set(all_hashes "")
foreach(certificate IN LISTS certificates)
	get_filename_component(certificate_name "${certificate}" NAME)
	hash_certificate("${certificate}" hash)

	set(ext 0)

	while (TRUE)
		list(FIND all_hashes "${hash}.${ext}" hash_exists)
		if (NOT hash_exists EQUAL -1)
			math (EXPR ext "${ext} + 1")
		else (NOT hash_exists EQUAL -1)
			break()
		endif (NOT hash_exists EQUAL -1)
	endwhile (TRUE)
	list(APPEND all_hashes "${hash}.${ext}")

	execute_process(
		COMMAND "${CMAKE_COMMAND}" -E create_symlink "${certificate_name}" "${hash}.${ext}"
		WORKING_DIRECTORY "${HASH_DIRECTORY}"
		RESULT_VARIABLE status
	)
	if(NOT status STREQUAL "0")
		message(FATAL_ERROR "Cannot prepare certificate alias ${hash}.${ext}")
	endif()

	darling_install_guest_files(ARCHIVE certificate-resources FILES "${certificate}"
		DESTINATION "${certificate_destination}"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0644 COMPONENT "${certificate_component}")
	darling_install_guest_symlink(ARCHIVE certificate-resources
		PATH "${certificate_destination}/${hash}.${ext}" TARGET "${certificate_name}"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0777 COMPONENT "${certificate_component}")
endforeach()

# build and install Security's `Certificates.bundle`
set(bundle_directory "${HASH_DIRECTORY}/Certificates.bundle")
set(bundle_resources "${CMAKE_CURRENT_SOURCE_DIR}/security-bundle-resources")
set(bundle_contents_files Info.plist version.plist)
set(bundle_resource_files
	Allowed.plist AppleESCertificates.plist AssetVersion.plist
	Blocked.plist GrayListedKeys.plist)
set(bundle_generated_files EVRoots.plist certsIndex.data certsTable.data)
set(bundle_inputs "${bundle_resources}/EVRoots.json")
set(bundle_outputs "")
foreach(name IN LISTS bundle_contents_files)
	list(APPEND bundle_inputs "${bundle_resources}/${name}")
	list(APPEND bundle_outputs "${bundle_directory}/Contents/${name}")
	darling_install_guest_files(ARCHIVE certificate-resources FILES "${bundle_resources}/${name}"
		DESTINATION "${bundle_destination}/Contents"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0644 COMPONENT "${certificate_component}")
endforeach()
foreach(name IN LISTS bundle_resource_files)
	list(APPEND bundle_inputs "${bundle_resources}/${name}")
	list(APPEND bundle_outputs "${bundle_directory}/Contents/Resources/${name}")
	darling_install_guest_files(ARCHIVE certificate-resources FILES "${bundle_resources}/${name}"
		DESTINATION "${bundle_destination}/Contents/Resources"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0644 COMPONENT "${certificate_component}")
endforeach()
foreach(name IN LISTS bundle_generated_files)
	set(generated "${bundle_directory}/Contents/Resources/${name}")
	list(APPEND bundle_outputs "${generated}")
	darling_install_guest_files(ARCHIVE certificate-resources FILES "${generated}"
		DESTINATION "${bundle_destination}/Contents/Resources"
		GUEST_UID 0 GUEST_GID 0 GUEST_MODE 0644 COMPONENT "${certificate_component}")
endforeach()

# Keep the generator opaque. Its known leaves form the dependency contract;
# neither archive creation nor installation recursively discovers its outputs.
add_custom_command(
	OUTPUT ${bundle_outputs}
	COMMAND "${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate-ca-bundle.py" "${HASH_DIRECTORY}"
	DEPENDS
		${certificates}
		${bundle_inputs}
		"${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate-ca-bundle.py"
	VERBATIM
)
add_custom_target(build-security-certificates ALL DEPENDS ${bundle_outputs})
darling_install_guest_archive(ARCHIVE certificate-resources DEPENDS build-security-certificates)
