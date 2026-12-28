# Make gzip documentation.				-*-Makefile-*-

# Copyright (C) 2006, 2009-2026 Free Software Foundation, Inc.

# This program is free software; you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation; either version 3 of the License, or
# (at your option) any later version.

# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.

# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.


# The customization variable CHECK_NORMAL_MENU_STRUCTURE is necessary with
# makeinfo versions ≥ 6.8.
MAKEINFO = @MAKEINFO@ -c CHECK_NORMAL_MENU_STRUCTURE=1

info_TEXINFOS = gzip.texi

gzip_TEXINFOS = fdl.texi

AM_MAKEINFOFLAGS = --no-split

# This replaces the usual Automake rule, so that the manual's
# UPDATED timestamp is that of gzip.texi's most recent repository commit,
# rather than the last-modified time of the gzip.texi working file.
# This can make the build more reproducible.
$(srcdir)/stamp-vti: $(srcdir)/gzip.texi $(top_srcdir)/configure
	$(AM_V_GEN)updated=$$( \
	  { git -C $(top_srcdir) diff --quiet HEAD \
	      -- $(subdir)/gzip.texi > /dev/null 2>&1 && \
	    TZ=UTC0 git -C $(top_srcdir) log -1 --format=%cd \
	      --date=format-local:%F \
	      -- $(subdir)/gzip.texi 2> /dev/null; } || \
	  TZ=UTC0 date -r $(srcdir)/gzip.texi +%F || \
	  TZ=UTC0 date +%F) && \
	printf > vti.tmp '%s\n' \
	  "@set UPDATED $$updated" \
	  "@set VERSION $(VERSION)"
	$(AM_V_at)if cmp -s vti.tmp $(srcdir)/version.texi; then \
	  rm vti.tmp; \
	else \
	  cp vti.tmp $@.tmp && \
	  mv $@.tmp $(srcdir)/version.texi; \
	fi
	$(AM_V_at)cp $(srcdir)/version.texi $@.tmp
	$(AM_V_at)mv $@.tmp $@
