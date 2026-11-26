# SPDX-FileCopyrightText: Copyright © DUNE Project contributors, see file LICENSE.md in module root
# SPDX-License-Identifier: LicenseRef-GPL-2.0-only-with-DUNE-exception

# if Python bindings are enabled, include necessary sub directories.
if (DUNE_ENABLE_PYTHONBINDINGS)
  add_subdirectory(geometry)
endif()

add_subdirectory(test)
