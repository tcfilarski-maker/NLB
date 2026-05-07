# NLB
Media/Advertisement of the movie/film industry, sports industry, music industry (specifically Rap, Pop, Country and EDM), and digital/modern art
export default function NLBWebsite() {
          <div>
            <p className="text-sm uppercase tracking-[0.25em] text-white/40 mb-3">
              About NLB
            </p>

            <h2 className="text-4xl md:text-5xl font-black mb-6 leading-tight">
              Designed To Stand Out.
            </h2>

            <p className="text-white/70 text-lg leading-relaxed mb-6">
              NLB combines modern design, cutting-edge technology, and strategic thinking to create experiences that drive measurable growth.
            </p>

            <p className="text-white/60 leading-relaxed">
              Whether you're launching a startup, scaling a brand, or modernizing your systems, NLB delivers solutions engineered for long-term impact.
            </p>
          </div>

          <div className="grid grid-cols-2 gap-5">
            <div className="rounded-[2rem] bg-gradient-to-br from-blue-500/20 to-transparent border border-white/10 p-8 h-48 flex items-end text-2xl font-bold">
              Innovation
            </div>

            <div className="rounded-[2rem] bg-gradient-to-br from-purple-500/20 to-transparent border border-white/10 p-8 h-64 flex items-end text-2xl font-bold">
              Strategy
            </div>

            <div className="rounded-[2rem] bg-gradient-to-br from-emerald-500/20 to-transparent border border-white/10 p-8 h-64 flex items-end text-2xl font-bold">
              Systems
            </div>

            <div className="rounded-[2rem] bg-gradient-to-br from-orange-500/20 to-transparent border border-white/10 p-8 h-48 flex items-end text-2xl font-bold">
              Growth
            </div>
          </div>
        </div>
      </section>

      {/* CTA */}
      <section className="max-w-5xl mx-auto px-6 py-24 text-center">
        <div className="rounded-[2.5rem] border border-white/10 bg-gradient-to-br from-white/10 to-white/5 p-12 md:p-16">
          <h2 className="text-4xl md:text-6xl font-black mb-6">
            Ready To Build?
          </h2>

          <p className="text-white/70 text-lg max-w-2xl mx-auto mb-8">
            Partner with NLB to create high-performance digital experiences that elevate your brand and accelerate growth.
          </p>

          <button className="rounded-2xl bg-white text-black px-8 py-4 text-lg font-bold hover:scale-105 transition-transform">
            Contact NLB
          </button>
        </div>
      </section>

      {/* Footer */}
      <footer className="border-t border-white/10">
        <div className="max-w-7xl mx-auto px-6 py-8 flex flex-col md:flex-row items-center justify-between gap-4 text-white/50">
          <div className="text-lg font-bold text-white">NLB</div>

          <div className="flex items-center gap-6 text-sm">
            <a href="#" className="hover:text-white transition-colors">
              Instagram
            </a>
            <a href="#" className="hover:text-white transition-colors">
              LinkedIn
            </a>
            <a href="#" className="hover:text-white transition-colors">
              Contact
            </a>
          </div>
        </div>
      </footer>
    </div>
  )
}
