project('numem', 'd', version: '1.6.15', meson_version: '>=1.4.0')

# Handle options.
backend = get_option('numem_backend')

# numem sources.
numem_inc = include_directories('source/')
numem_src = files(
	'source/numem/core/atomic.d',
	'source/numem/core/attributes.d',
	'source/numem/core/cpp.d',
	'source/numem/core/exception.d',
	'source/numem/core/hooks.d',
	'source/numem/core/lifetime.d',
	'source/numem/core/math.d',
	'source/numem/core/memory.d',
	'source/numem/core/meta.d',
	'source/numem/core/package.d',
	'source/numem/core/traits.d',
	'source/numem/core/types.d',

	'source/numem/casting.d',
	'source/numem/comparison.d',
	'source/numem/compiler.d',
	'source/numem/heap.d',
	'source/numem/lifetime.d',
	'source/numem/object.d',
	'source/numem/optional.d',
	'source/numem/package.d',
	'source/numem/rc.d',
	'source/numem/sorting.d',
	'source/numem/volatile.d',
)

# Select backend
if backend == 'libc'
	add_project_arguments('--defaultlib=', language: 'd')
	
	# Do nothing, is already implemented in core code.
elif backend == 'wasm'
	add_project_arguments('--defaultlib=', language: 'd')
	
	numem_inc += include_directories('modules/hookset-wasm/source/')
	numem_src += files(
		'modules/hookset-wasm/source/hookset.d',
		'modules/hookset-wasm/source/walloc.d',
	)
elif backend == 'dgc'

	numem_inc += include_directories('modules/hookset-wasm/source/')
	numem_src += files(
		'modules/hookset-wasm/source/hookset.d',
		'modules/hookset-wasm/source/walloc.d',
	)
endif

# Build
numem_lib = library(
	'numem',
	numem_src,
	include_directories: numem_inc,
	install: true,
)
numem_dep = declare_dependency(
	include_directories: numem_inc, 
	link_with: numem_lib
)

# Installation.
if not meson.is_subproject()
	pkgc = import('pkgconfig')
	pkgc.generate(
		name: 'numem',
		libraries: [numem_lib],
		subdirs: 'd/numem',
		version: meson.project_version(),
		description: 'NuMem',
	)
	install_subdir('source/numem/', install_dir: 'include/d/numem/')
endif