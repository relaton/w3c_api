# frozen_string_literal: true

source "https://rubygems.org"

# Specify your gem's dependencies in gemspec
gemspec

gem "bundler"
# TEMP: pin lutaml to main for Ruby 4.1. The released 0.12.47 ships a
# prebuilt darwin 4.1 native extension that aborts the process when the KV
# plan lane first registers (dyld "missing symbol called": impl_rstring_len,
# impl_rstring_ptr, impl_rarray_len, impl_rtypeddata_get_data and
# impl_rtypeddata_p are not exported by Ruby 4.1.0) — lutaml/lutaml#1944.
# Main withholds the 4.1 platform leg (lutaml/lutaml#1937), so this resolves
# to a source build instead. Return to the released pin with the next lutaml
# release that carries the fix.
gem "lutaml", git: "https://github.com/lutaml/lutaml.git", ref: "7d325b9dd1bac5091340ade5f3d5870e4f96f132"

# TEMP: ride lutaml-hal main for the yeptris JSON parse (lutaml-hal#25) —
# the released 0.2.7 expects the Faraday json middleware to have parsed the
# body, which this stack no longer installs. Return to a released pin with
# the next lutaml-hal release.
gem "lutaml-hal", github: "lutaml/lutaml-hal", branch: "main"
gem "rake"
gem "rspec"
gem "rubocop"
gem "rubocop-performance"
gem "rubocop-rake"
gem "rubocop-rspec"
gem "simplecov"
gem "vcr"
